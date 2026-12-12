# Snowflake Access Governance with Okta

**Access to data follows Okta groups. No one-off grants, and offboarding is automatic.**

This lab untangles a data-platform permissions model. Instead of granting Snowflake access by hand, Okta is the single source of truth for **who** gets access, and Snowflake roles define **what** that access allows. Joiners, movers and leavers are handled automatically with SCIM, users sign in with SAML SSO, and access review queries surface anything that drifts outside the model.

## The problem

- Access gets granted by hand to individual users.
- People who change teams keep their old access.
- People who leave keep a working account until someone remembers to remove it.
- Nobody can quickly answer "who can see this data, and why?"

## The solution

```mermaid
flowchart LR
    HR[New hire / role change / leaver] --> OKTA[Okta groups<br/>OKTA_ANALYST_READ<br/>OKTA_DATA_ENGINEER<br/>OKTA_PLATFORM_ADMIN]
    OKTA -- SCIM: create / update / disable users<br/>push groups as roles --> ROLES[Okta-managed roles<br/>OKTA_*]
    OKTA -- SAML SSO --> LOGIN[Snowflake sign-in]
    ROLES --> FUNC[Functional roles<br/>ANALYST_READ<br/>DATA_ENGINEER<br/>PLATFORM_ADMIN]
    FUNC --> DATA[(Warehouses, RAW and<br/>CURATED schemas)]
```

**Okta decides who. Snowflake decides what.** The only way to reach data is to be in the right Okta group.

## Role model

| Okta group | Snowflake role | Access |
|---|---|---|
| `OKTA_ANALYST_READ` | `ANALYST_READ` | Read `CURATED` only. No raw data, no writes. |
| `OKTA_DATA_ENGINEER` | `DATA_ENGINEER` | Read/write and create in `RAW` and `CURATED`. |
| `OKTA_PLATFORM_ADMIN` | `PLATFORM_ADMIN` | Manage objects through SYSADMIN. No security or billing admin. |
| *(none)* | `ACCOUNTADMIN` | Break-glass admin only (password + MFA). Never granted through Okta. |

**Design choices**
- **Two layers of roles:** Okta-managed `OKTA_*` roles plug into functional roles, so Okta changes membership without touching permissions.
- **Future grants:** new curated tables are readable by analysts automatically.
- **Least-privilege integration:** Okta acts as a dedicated `OKTA_PROVISIONER` role that can only create users and roles.
- **Sensitive columns stay in RAW:** the curated table leaves out customer emails.

## Results

| Test | Result |
|---|---|
| Okta creates Snowflake users (SCIM) | ✅ 3 users created by Okta |
| Okta groups pushed as Snowflake roles | ✅ Roles owned and granted by `OKTA_PROVISIONER` |
| Sign in through Okta (SAML) | ✅ Snowflake tile on each user's Okta dashboard |
| Analyst reads `RAW` | ❌ Denied (as designed) |
| Engineer writes to `RAW` | ✅ Allowed |
| Mover: group change in Okta | ✅ Snowflake roles updated automatically |
| Leaver: deactivated in Okta | ✅ Snowflake user `disabled = true` |
| One-off grants outside Okta | ✅ None, apart from the break-glass admin |

## Build walkthrough

### 1. Create the Okta groups
One group per access level, with one test user each.

<img width="1675" height="704" alt="Screenshot 2026-12-11 at 14 17 22" src="https://github.com/user-attachments/assets/0a7cdf6a-8267-467d-b4a4-91035b675a84" />

<img width="1693" height="710" alt="Screenshot 2026-12-11 at 14 18 32" src="https://github.com/user-attachments/assets/159da556-a95e-43ae-9721-e560877459d9" />

<img width="1688" height="690" alt="Screenshot 2026-12-11 at 14 19 27" src="https://github.com/user-attachments/assets/4ea57566-e889-47e0-80e1-1fdc8d75fbce" />

### 2. Build the data and roles in Snowflake
Two warehouses, an `ANALYTICS` database with `RAW` and `CURATED` schemas and fake sample data, and least-privilege functional roles.

<img width="491" height="596" alt="Screenshot 2026-12-11 at 14 26 39" src="https://github.com/user-attachments/assets/a998f832-f565-49f0-ac25-625d7e732cfc" />

<img width="1910" height="970" alt="Screenshot 2026-12-11 at 14 30 34" src="https://github.com/user-attachments/assets/cf527555-65df-4b24-9ada-7a6ad17056d8" />

<img width="1863" height="701" alt="Screenshot 2026-12-11 at 14 33 04" src="https://github.com/user-attachments/assets/9d725906-8586-4677-94cf-586ac57bc52b" />

### 3. Add the Snowflake app in Okta (SAML)
Added the Snowflake app from the Okta catalog, chose SAML 2.0, and set the username to the Okta username so both systems identify users the same way.

<img width="1243" height="490" alt="Screenshot 2026-12-11 at 14 39 03" src="https://github.com/user-attachments/assets/917e9cb5-2568-4f4c-9e3b-c11354abc0cd" />

<img width="1564" height="542" alt="Screenshot 2026-12-11 at 14 39 59" src="https://github.com/user-attachments/assets/420f7c8c-6d9b-46c3-8fe3-e3b560c51485" />

<img width="1123" height="642" alt="Screenshot 2026-12-11 at 23 46 46" src="https://github.com/user-attachments/assets/8d2a488d-70d8-4c6f-a566-a9edf7a8e14b" />

<img width="1358" height="547" alt="Screenshot 2026-12-11 at 14 44 38" src="https://github.com/user-attachments/assets/611d1e98-88c8-49c4-8ebb-a12796e736f4" />

<img width="754" height="600" alt="Screenshot 2026-12-11 at 14 45 09" src="https://github.com/user-attachments/assets/746a4839-f4eb-4095-855e-4cac81ccd55e" />


### 4. Create the SAML integration in Snowflake

<img width="1653" height="896" alt="Screenshot 2026-12-11 at 14 55 34" src="https://github.com/user-attachments/assets/d9546320-c890-450a-a1c9-5e6b4980ec41" />

<img width="1240" height="780" alt="Screenshot 2026-12-11 at 14 56 03" src="https://github.com/user-attachments/assets/e3fcc00b-5c24-4c7a-96c2-b192d1357271" />

<img width="1521" height="719" alt="Screenshot 2026-12-11 at 15 26 48" src="https://github.com/user-attachments/assets/5db3ab33-7e31-4cbb-be71-b5dcf47b75f6" />

### 5. Assign the groups and turn on provisioning (SCIM)
Okta connects with a SCIM token issued to the least-privilege `OKTA_PROVISIONER` role, and is allowed to create, update and deactivate users.

<img width="1151" height="788" alt="Screenshot 2026-12-11 at 15 30 50" src="https://github.com/user-attachments/assets/55565ff0-1fa4-4910-90e4-a9f66f40d31f" />

<img width="1200" height="806" alt="Screenshot 2026-12-11 at 15 31 16" src="https://github.com/user-attachments/assets/0d318da7-63bb-4901-a278-92899f39c0ae" />

## Created a least-privilege OKTA_PROVISIONER role and a SCIM integration so Okta can create, update and disable Snowflake users, then generated the access token that connects Okta to Snowflake.

<img width="1916" height="794" alt="Screenshot 2026-12-11 at 14 34 10" src="https://github.com/user-attachments/assets/635b31cf-8fbf-4e2f-bdda-7159014da210" />

<img width="1142" height="703" alt="Screenshot 2026-12-11 at 15 38 50" src="https://github.com/user-attachments/assets/7eff1be2-1d79-4f6e-84ba-eb255c155463" />

<img width="1302" height="719" alt="Screenshot 2026-12-11 at 15 40 04" src="https://github.com/user-attachments/assets/2bcf8389-059a-4a08-8639-21fe58833701" />

### 6. Okta creates the users automatically
Nobody ran `CREATE USER`. Okta created Ana, Eli and Pat.

<img width="1902" height="811" alt="Screenshot 2026-12-11 at 15 43 17" src="https://github.com/user-attachments/assets/8daa3986-0bee-4910-9a38-3e842726073c" />

### 7. Push groups as Snowflake roles
Each Okta group became a Snowflake role owned by `OKTA_PROVISIONER`. Note `granted_by = OKTA_PROVISIONER`: Okta granted Ana's access, not a person.

<img width="1206" height="809" alt="Screenshot 2026-12-11 at 15 45 00" src="https://github.com/user-attachments/assets/91e4608d-059c-42c4-8a3e-36f67ddbecd9" />

<img width="1861" height="830" alt="Screenshot 2026-12-11 at 15 45 45" src="https://github.com/user-attachments/assets/30bbac4a-447c-4071-8700-ac791f74a8d8" />

<img width="1859" height="662" alt="Screenshot 2026-12-11 at 15 46 50" src="https://github.com/user-attachments/assets/88d3a3cf-e5a6-47a8-bdbe-07f85fbe816a" />

### 8. Prove least privilege

## Ana (analyst)** signs in from her Okta dashboard and is blocked from the raw schema.

<img width="1916" height="522" alt="Screenshot 2026-12-11 at 15 49 47" src="https://github.com/user-attachments/assets/0f6b2e11-0f6c-4a33-9acb-0c3e036e2bbb" />

<img width="1701" height="766" alt="Screenshot 2026-12-11 at 15 51 49" src="https://github.com/user-attachments/assets/a1091bf7-83b0-404e-9f93-bfd54f74384e" />

<img width="1007" height="592" alt="Screenshot 2026-12-11 at 15 52 44" src="https://github.com/user-attachments/assets/78471842-97c3-4265-899e-0fa648880e19" />

<img width="1293" height="736" alt="Screenshot 2026-12-11 at 15 53 46" src="https://github.com/user-attachments/assets/09894459-7718-4b22-8b3b-b91e2de29204" />

## Eli (engineer)** signs in the same way and can write to the raw schema.

<img width="1362" height="586" alt="Screenshot 2026-12-11 at 15 55 30" src="https://github.com/user-attachments/assets/c74a49ce-faf4-439a-a45c-bcf48e0a6de7" />

<img width="1369" height="662" alt="Screenshot 2026-12-11 at 15 56 46" src="https://github.com/user-attachments/assets/09afaf04-cb94-4ba4-a64c-55f6687a487c" />

### 9. Mover: Ana changes teams in Okta
Moved Ana from `OKTA_ANALYST_READ` to `OKTA_DATA_ENGINEER` in Okta only. Snowflake updated her roles automatically.

<img width="1182" height="661" alt="Screenshot 2026-12-11 at 16 05 23" src="https://github.com/user-attachments/assets/1660ef7b-18d3-41de-ade6-36858971b40c" />

<img width="1200" height="687" alt="Screenshot 2026-12-11 at 16 08 36" src="https://github.com/user-attachments/assets/18cbf03c-3e80-49b6-a7aa-9644a2d78bae" />

<img width="1838" height="758" alt="Screenshot 2026-12-11 at 16 09 28" src="https://github.com/user-attachments/assets/f54498d5-d43f-42aa-9cba-526259a10a19" />

### 10. Leaver: Eli is deactivated in Okta
Deactivating Eli in Okta disabled his Snowflake user automatically.

<img width="1181" height="673" alt="Screenshot 2026-12-11 at 16 11 39" src="https://github.com/user-attachments/assets/2ec285db-b5e3-4cb8-ac82-04ad8ac04cb7" />

<img width="1851" height="717" alt="Screenshot 2026-12-11 at 16 15 22" src="https://github.com/user-attachments/assets/bde241fe-d2b8-42a5-baee-f03022707fa7" />

### 11. Access review

## Who has which role**, including inherited roles. Ana still shows her old analyst role because Account Usage views lag by up to about 2 hours. The real-time check in step 9 shows the correct state.

<img width="1363" height="715" alt="Screenshot 2026-12-11 at 22 16 47" src="https://github.com/user-attachments/assets/dbe10df9-b80e-4bba-8cf2-20702f87b9ca" />

## One-off grants outside Okta:** only the break-glass admin. Every other user's access comes from Okta.

<img width="1465" height="777" alt="Screenshot 2026-12-11 at 22 17 48" src="https://github.com/user-attachments/assets/e3796fa2-0bb5-4869-9b1d-973282e233f1" />

## Stale accounts:** Pat has never signed in, so he's flagged for review.

<img width="1526" height="813" alt="Screenshot 2026-12-11 at 22 18 16" src="https://github.com/user-attachments/assets/6b1d3442-f11c-4ce6-b349-753257c3f74f" />

## ACCOUNTADMIN holders:** only the break-glass admin.

<img width="1431" height="716" alt="Screenshot 2026-12-11 at 22 19 45" src="https://github.com/user-attachments/assets/17d81312-88bd-4078-ace7-7835fb17bcb9" />

## Repository structure

```
snowflake-okta-access-governance/
├── README.md
├── docs/BUILD_GUIDE.md          # Step-by-step build instructions
├── sql/
│   ├── 01_setup_objects.sql     # Warehouses, database, schemas, sample data
│   ├── 02_functional_roles.sql  # ANALYST_READ, DATA_ENGINEER, PLATFORM_ADMIN
│   ├── 03_scim_integration.sql  # Okta SCIM provisioning (least-privilege role)
│   ├── 04_saml_integration.sql  # Okta SAML SSO
│   ├── 05_map_okta_roles.sql    # Plug Okta roles into functional roles
│   ├── 06_access_review.sql     # Access review and drift queries
│   └── 07_lifecycle_tests.sql   # Joiner / mover / leaver tests
└── screenshots/
```

## What I'd add in production
- **HR-driven groups:** Okta group rules driven by HR attributes (department, title), so joiners need zero manual steps.
- **Access requests:** time-limited elevated access with manager approval (Okta Identity Governance).
- **Scheduled reviews:** review queries on a schedule, results sent to data owners, alerts on any one-off grant.
- **Infrastructure as code:** Snowflake roles and grants managed with Terraform through pull requests.
- **Masking and row-level policies** on sensitive columns.
- **Network policies,** plus MFA on the break-glass admin.
- **SCIM token rotation** before its six-month expiry.

## Lessons learned
- **Only one SSO integration can be enabled.** My first trial used Google sign-in, which left the admin without a password. I rebuilt in a new account with a password + MFA break-glass admin that Okta never manages.
- **Avoid circular role grants.** `PLATFORM_ADMIN` contains SYSADMIN, so it can't also be granted to SYSADMIN.
- **The Okta subdomain is only the account identifier.** Okta adds `.snowflakecomputing.com` itself, and entering it twice breaks SCIM.
- **Account Usage views lag** up to about 2 hours. Use the SHOW commands for real-time checks.
- All data is fake. No tokens, secrets or certificates are stored in this repo.

## Skills demonstrated
Okta (SAML SSO, SCIM provisioning, Push Groups) · Snowflake RBAC (functional roles, role hierarchy, future grants) · Joiner/mover/leaver automation · Least privilege · Access reviews and drift detection · SQL (recursive CTEs, Account Usage views) · Documentation
