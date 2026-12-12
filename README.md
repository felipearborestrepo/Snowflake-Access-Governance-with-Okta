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

| | | |
|---|---|---|
| ![Analyst group](<img width="1675" height="704" alt="Screenshot 2026-12-11 at 14 17 22" src="https://github.com/user-attachments/assets/3e350f8d-19df-421d-a46b-6edaf40e6407" />
) | ![Engineer group](<img width="1693" height="710" alt="Screenshot 2026-12-11 at 14 18 32" src="https://github.com/user-attachments/assets/19605008-2be0-4779-a5a4-4d3c5834639e" />
) | ![Admin group](<img width="1688" height="690" alt="Screenshot 2026-12-11 at 14 19 27" src="https://github.com/user-attachments/assets/916c704c-4695-45e4-96aa-a8ec1acbb0e2" />
) |

### 2. Build the data and roles in Snowflake
Two warehouses, an `ANALYTICS` database with `RAW` and `CURATED` schemas and fake sample data, and least-privilege functional roles.

![Setup objects](screenshots/04-snowflake-setup-objects.png)
![Role hierarchy](screenshots/05-snowflake-role-hierarchy.png)

### 3. Add the Snowflake app in Okta (SAML)
Added the Snowflake app from the Okta catalog, chose SAML 2.0, and set the username to the Okta username so both systems identify users the same way.

| | |
|---|---|
| ![Browse catalog](screenshots/06-okta-browse-catalog.png) | ![Add Snowflake](screenshots/07-okta-add-snowflake-app.png) |
| ![SAML selected](screenshots/08-okta-saml-selected.png) | ![Username format](screenshots/09-okta-username-format.png) |

![SAML metadata](screenshots/10-okta-saml-metadata.png)

### 4. Create the SAML integration in Snowflake
![SAML integration](screenshots/11-snowflake-saml-integration.png)

### 5. Assign the groups and turn on provisioning (SCIM)
Okta connects with a SCIM token issued to the least-privilege `OKTA_PROVISIONER` role, and is allowed to create, update and deactivate users.

| | |
|---|---|
| ![Group assignments](screenshots/12-okta-group-assignments.png) | ![User assignments](screenshots/13-okta-user-assignments.png) |
| ![SCIM verified](screenshots/14-okta-scim-verified.png) | ![Provisioning settings](screenshots/15-okta-provisioning-settings.png) |

### 6. Okta creates the users automatically
Nobody ran `CREATE USER`. Okta created Ana, Eli and Pat.

![Users created by SCIM](screenshots/16-scim-users-created.png)

### 7. Push groups as Snowflake roles
Each Okta group became a Snowflake role owned by `OKTA_PROVISIONER`. Note `granted_by = OKTA_PROVISIONER`: Okta granted Ana's access, not a person.

![Push groups](screenshots/17-okta-push-groups-active.png)
![Okta roles in Snowflake](screenshots/18-okta-roles-in-snowflake.png)
![Role granted by Okta](screenshots/19-role-granted-by-okta.png)

### 8. Prove least privilege
**Ana (analyst)** signs in from her Okta dashboard and is blocked from the raw schema.

| | |
|---|---|
| ![Ana Okta dashboard](screenshots/20-ana-okta-dashboard.png) | ![Ana signed in](screenshots/21-ana-signed-in-snowflake.png) |

![Analyst denied raw](screenshots/22-analyst-denied-raw.png)

**Eli (engineer)** signs in the same way and can write to the raw schema.

| | |
|---|---|
| ![Eli Okta dashboard](screenshots/23-eli-okta-dashboard.png) | ![Engineer write](screenshots/24-engineer-write-raw.png) |

### 9. Mover: Ana changes teams in Okta
Moved Ana from `OKTA_ANALYST_READ` to `OKTA_DATA_ENGINEER` in Okta only. Snowflake updated her roles automatically.

| | |
|---|---|
| ![Removed from analyst](screenshots/25-mover-removed-from-analyst.png) | ![Added to engineer](screenshots/26-mover-added-to-engineer.png) |

![Mover Snowflake updated](screenshots/27-mover-snowflake-updated.png)

### 10. Leaver: Eli is deactivated in Okta
Deactivating Eli in Okta disabled his Snowflake user automatically.

![Leaver disabled](screenshots/28-leaver-disabled.png)

### 11. Access review

| Review | What it shows |
|---|---|
| ![Who has what](screenshots/29-review-who-has-what.png) | **Who has which role**, including inherited roles. Ana still shows her old analyst role because Account Usage views lag by up to about 2 hours. The real-time check in step 9 shows the correct state. |
| ![One-off grants](screenshots/30-review-one-off-grants.png) | **One-off grants outside Okta:** only the break-glass admin. Every other user's access comes from Okta. |
| ![Stale accounts](screenshots/31-review-stale-accounts.png) | **Stale accounts:** Pat has never signed in, so he's flagged for review. |
| ![ACCOUNTADMIN holders](screenshots/32-review-accountadmin.png) | **ACCOUNTADMIN holders:** only the break-glass admin. |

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
