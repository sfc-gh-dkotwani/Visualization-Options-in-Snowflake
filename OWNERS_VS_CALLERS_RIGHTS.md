# Owner's vs. Caller's Rights: Streamlit in Snowflake and App Runtime

*One-pager based on the Order Review demo (`VISUALIZATION_DB.ORDER_REVIEW`). Same app built twice: `streamlit/` and `app-runtime/`.*

## 1. The two models

| | Owner's rights | Caller's rights (restricted) |
|---|---|---|
| Query runs as | The app's **owner role** (here SYSADMIN) | The **signed-in viewer** (user + default role) |
| Viewer needs grants on data? | No: the app's grants apply | Yes: the viewer's grants apply |
| Masking / row access evaluate against | Owner role | **Viewer's** roles |
| Good for | Controlled writes, shared reference data | Per-user reads where governance must follow the viewer |

**Key point: the developer picks per query.** The HTTP method (GET/POST) or the tab doesn't decide it. What decides it is which connection or client runs the query. Both apps here read History as the caller and write flags as the owner.

## 2. "Restricted": the safety cap

A caller's-rights query is allowed only if **both** checks pass:

```
allowed = viewer's own privileges  ∩  CALLER grants given to the app owner role
```

An admin with `MANAGE CALLER GRANTS` sets the cap once (`setup.sql`, Part 2):

```sql
GRANT CALLER DATA READ ON SCHEMA VISUALIZATION_DB.ORDER_REVIEW TO ROLE SYSADMIN;
GRANT CALLER USAGE      ON WAREHOUSE VISUALIZATION_WH          TO ROLE SYSADMIN;
```

So an app owned by SYSADMIN can act as the caller only to *read this schema* and *use this warehouse*. Even a highly privileged viewer can't make the app do more.

## 3. Governance used in the demo

`ORDER_FLAGS.FLAGGED_BY_EMAIL` has the masking policy `MASK_EMAIL_TO_DOMAIN`:

```sql
CASE WHEN IS_ROLE_IN_SESSION('ORDER_REVIEWER') THEN val
     ELSE REGEXP_REPLACE(val, '^[^@]+', '***') END
```

- If History ran as the owner, every viewer would see the same thing.
- Because History runs as the caller, an `ORDER_REVIEWER` user sees `alice@example.com` and a `VIS_DEMO_VIEWER` user sees `***@example.com`.

## 4. Streamlit in Snowflake implementation (`streamlit/streamlit_app.py`)

```python
conn = st.connection("snowflake")                                      # owner's rights
session = conn.session()
caller_session = st.connection("snowflake-callers-rights").session()   # caller's rights
```

| App action | Line(s) | Session | Runs as |
|---|---|---|---|
| Explore (KPIs, charts, order list) | 26–72 | `session` | Owner |
| Flag an order (INSERT) | 161–164 | `session` | Owner. User name and email come from `st.user` and are stored as values. |
| History (`CURRENT_ROLE()` + SELECT) | 173–174 | `caller_session` | **Viewer** |

How it works:

- **Runtime:** works only on the **container runtime** (Streamlit 1.53.1 or later), not the warehouse runtime.
- **Identity:** the platform issues a short-lived token for the signed-in user (about 2 minutes). The `snowflake-callers-rights` connection opens a session with it.
- **Role:** the session uses the viewer's **default role**, captured when the app session starts. It is *not* the role selected in the Snowsight menu.
- **Caching:** cache caller results per user (`st.cache_data(scope="session")`), never globally. A global cache would leak one viewer's data to another.

## 5. App Runtime implementation (`app-runtime/`)

`lib/snowflake.ts` wraps `@snowflake/sar-sdk` and exposes two clients:

```ts
snowflake.query(sql, { binds })      // owner's rights: app service identity
const caller = await asCaller()       // caller's rights for THIS request
caller.query(sql)
```

How `asCaller()` knows the viewer:

1. The user opens the app URL, and Snowflake's ingress authenticates them (SSO/MFA).
2. Ingress adds the header **`sf-context-current-user-token`** to each request.
3. `asCaller({ headers: await headers() })` opens a session as that user. It is valid for **that request only**; never cache it or share it across users.

| App action | File | Client | Runs as |
|---|---|---|---|
| History | `app/api/flags/route.ts` `GET` (lines 9–25) | `asCaller()` | **Viewer** |
| Who is the viewer (replaces `st.user`) | `lib/viewer.ts` | `asCaller()` + `SYS_CONTEXT('SNOWFLAKE$SESSION','PRINCIPAL_NAME'/'PRINCIPAL_EMAIL')` | Viewer (no caller grant needed) |
| Flag an order (INSERT) | `app/api/flags/route.ts` `POST` (lines 42–48) | `getViewer()` then `snowflake.query` | Viewer for identity, **owner** for the write |
| Label "caller" vs "dev" | `lib/run-as.ts` `withCaller()` | Either | Helper |

**Dev vs deployed:** under `next dev` (local or Workspaces **Preview**), `callerAsOwner: development` makes `asCaller()` fall back to the developer's own connection. **Preview never shows real caller's rights.** Test masking only in the deployed app.

## 6. Request walkthrough (History tab, both apps)

1. A viewer opens the app, and the platform supplies the viewer's identity (Streamlit token or App Runtime ingress header).
2. The app sends the History query through the **caller** connection or client.
3. Snowflake checks the cap (caller grants to SYSADMIN), then the viewer's grants (`VIS_DEMO_VIEWER` reads the schema and uses the warehouse).
4. The masking policy evaluates the viewer's roles and returns a full or masked email.
5. Flag submissions go through the **owner**, so viewers need no INSERT privilege and the app controls validation.

## 7. Side by side

| | Streamlit in Snowflake | App Runtime |
|---|---|---|
| Default | Owner's rights | Owner's rights |
| Turn on caller's rights | `st.connection("snowflake-callers-rights")` | `await asCaller()` |
| Granularity | Per session object | Per request, per query |
| Viewer identity | `st.user` | Caller query on `SYS_CONTEXT` |
| Role used | Viewer's default role | Viewer's default role *(not verified in docs for App Runtime)* |
| Works in preview | No (deployed, container runtime) | No (`next dev` uses the developer's connection) |
| Admin setup | `GRANT CALLER …` to owner role | Same |

## 8. Things to watch for

- **Secondary roles.** `IS_ROLE_IN_SESSION` counts **secondary roles**. A user with `DEFAULT_SECONDARY_ROLES = ('ALL')` who also holds `ORDER_REVIEWER` sees unmasked data even when the primary role is `VIS_DEMO_VIEWER`. Test with a dedicated user that has `DEFAULT_SECONDARY_ROLES = ()`.
- **Default role, not the selected role.** To test as a different role, change the user's default role or use a separate test user.
- **Missing caller grants.** If the caller grants are missing, History fails with a permission error; the app shows "Caller grants may be missing".
- **Viewer warehouse.** Caller queries need the viewer to have USAGE on a warehouse (and a default warehouse set).

## 9. Summary

Use owner's rights for what the app controls (writes, curated shared data). Use caller's rights for reads that must respect each user's RBAC, masking and row access. Restricted caller's rights let admins cap what any app can do as a user, so existing Snowflake governance carries into apps without re-implementing security.

*Sources: Snowflake docs ([App Runtime: Develop in Workspaces](https://docs.snowflake.com/en/developer-guide/snowflake-app-runtime/workspaces), [Get started with App Runtime](https://docs.snowflake.com/en/developer-guide/snowflake-app-runtime/getting-started), Streamlit restricted caller's rights), and the demo code in this folder.*
