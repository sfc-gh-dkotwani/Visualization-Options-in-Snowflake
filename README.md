# Order Review: Streamlit in Snowflake vs Snowflake App Runtime

The same small "Order review" app built twice, so you can compare the two platforms on one task and see **owner's rights vs caller's rights** in practice.

| Platform | Folder | Stack |
|---|---|---|
| Streamlit in Snowflake (container runtime) | `streamlit/` | Python |
| Snowflake App Runtime | `app-runtime/` | Next.js / TypeScript |

Both apps have three tabs:
- **Explore**: orders and revenue, queried with the app owner's rights.
- **Flag an order**: a validated write-back, performed with the owner's rights, so viewers need no INSERT privilege.
- **History**: read with the **signed-in user's rights**, so a masking policy on the email column shows full emails to `ORDER_REVIEWER` and masked emails to everyone else.

Data: `SNOWFLAKE_SAMPLE_DATA.TPCH_SF1.ORDERS` plus one small table (`ORDER_FLAGS`) created by `setup.sql`.

## Prerequisites
- A Snowflake account with Streamlit container runtime and App Runtime enabled (App Runtime is not available on trial accounts).
- Snowflake CLI 3.26 or later; Node.js 22 or later (App Runtime only).
- Permission to create roles, a warehouse and a database, or an admin who can run `00_prereqs.sql` for you.

## Setup
1. **Names.** The files are preconfigured for database `VISUALIZATION_DB`, schema `ORDER_REVIEW` and warehouse `VISUALIZATION_WH`. To use other names, search and replace those three values across the folder, including `streamlit/snowflake.yml`, `streamlit/streamlit_app.py`, `app-runtime/app.yml`, `app-runtime/lib/constants.ts`, `00_prereqs.sql` and `setup.sql`.
2. **Prerequisites.** Run `00_prereqs.sql` as ACCOUNTADMIN. It creates the warehouse, database, schema and the two demo roles, and grants the roles to your user. Replace `<YOUR_USER>` first.
3. **Objects.** Run `setup.sql`: Part 1 as SYSADMIN (table and masking policy), Part 2 as ACCOUNTADMIN (caller grants). Use a dedicated least-privilege owner role instead of SYSADMIN for real deployments.
4. **User defaults.** Each viewer needs a default warehouse they can use (for example `ALTER USER <user> SET DEFAULT_WAREHOUSE = VISUALIZATION_WH`). Caller's-rights queries use the viewer's default role and default warehouse.

## Deploy
```bash
# Streamlit (container runtime)
cd streamlit && snow streamlit deploy --replace

# App Runtime
cd app-runtime && npm ci && snow app deploy --verbose
```
Then grant USAGE on each app to the roles that should open it.

## Try it
1. Open each app as a user with `ORDER_REVIEWER`, flag an order, and open **History**: the email is shown in full.
2. Open it as a user with only `VIS_DEMO_VIEWER`: the email is masked, and the flag still works.
3. In a worksheet as `VIS_DEMO_VIEWER`, try to INSERT into `ORDER_FLAGS`: it fails. Only the app can write, with owner's rights.

## Testing tips
- Use dedicated test users with `DEFAULT_SECONDARY_ROLES = ()`. A user with secondary roles active also holds their other roles, so masking can appear not to work.
- Caller's rights are not available in Workspaces Preview or `npm run dev`. Test History in the deployed app.
- If History fails, check that the viewer has a usable default warehouse and that the caller grants in `setup.sql` Part 2 exist.

## Cost
Managed App Runtime compute bills while the app runs, so suspend it when not in use: `ALTER APPLICATION SERVICE <name> SUSPEND;`. Both apps also use the query warehouse.

## Cleanup
Drop the apps, then `DROP DATABASE VISUALIZATION_DB; DROP WAREHOUSE VISUALIZATION_WH;` and drop the two demo roles.

See `OWNERS_VS_CALLERS_RIGHTS.md` for how each app implements owner's vs caller's rights.
