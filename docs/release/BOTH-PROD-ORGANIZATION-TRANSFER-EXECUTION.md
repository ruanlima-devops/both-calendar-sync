# Both — PROD Organization Transfer Execution

**Executed (UTC):** 2026-11-30T14:46:14Z (±)  
**Authorization:** PO explicit — Free→Free transfer of Both PROD only  
**Mutations:** GitHub disconnect PROD · transfer · GitHub reconnect (deploy OFF)  
**Not done:** Pro upgrade · Custom Domain · deploy · signup · Stripe Live · OAuth enable · migrations

---

## 1. Authorization

| Item | Value |
|------|-------|
| SUPABASE_TRANSFER_AUTHORIZED | **YES** |
| Project | Both PROD `djxulqyuafhihmuyzvvk` |
| From | Both Calendar Sync `otaqdspnjsewiymnqbmr` Free |
| To | Both Production `ufxaefwnhwzxafvajsfg` Free |
| STAGE | Must not move — `qszggrrjhcwltnmxpxcy` |

---

## 2. Preflight (PASS)

| Check | Result |
|-------|--------|
| Signed-in owner | `bothcalendarsync@gmail.com` (sole Owner) |
| Source Owner | PASS |
| Dest membership | PASS (Both Production selectable) |
| Project ref | `djxulqyuafhihmuyzvvk` |
| Source org | Both Calendar Sync Free |
| Dest Free / empty | PASS (0 projects before transfer) |
| STAGE healthy | ACTIVE / API auth health HTTP 401 without key |
| PROD API | `https://djxulqyuafhihmuyzvvk.supabase.co` responding |
| Signup | OFF |
| Google / Azure Auth | Disabled |
| Edge Functions PROD | none deployed |
| Custom Domain | Pro add-on (inactive) |
| Overdue invoices / restore | none observed |

---

## 3. GitHub baseline (PROD)

| Field | Pre-state |
|-------|-----------|
| Repo | `ruanlima-devops/both-calendar-sync` |
| Working directory | `.` |
| Deploy to production | **OFF** |
| Production branch | empty / n/a |
| Automatic branching | OFF (Free) |

Disconnect: Project Settings → Integrations → **Disable integration** (project-scoped).  
Org Integrations after disconnect: only **Both STAGE** remained on source org.  
Account-wide OAuth **not** revoked.

`GITHUB_PROD_DISCONNECT=PASS` · `STAGE_GITHUB_PRESERVED=PASS`

---

## 4. Transfer eligibility recheck

Transfer dialog → target **Both Production**:

- No “Project cannot be transferred” / GitHub blocker cleared  
- Transfer Project enabled  
- Free→Free · no upgrade required  

`PROJECT_TRANSFER_PREVIEW=PASS` · `NO_ADDITIONAL_COST=PASS`

---

## 5. Transfer result

| Field | After |
|-------|-------|
| PROD org | **Both Production** `ufxaefwnhwzxafvajsfg` |
| STAGE org | **Both Calendar Sync** `otaqdspnjsewiymnqbmr` (STAGE only) |
| Project ref | **`djxulqyuafhihmuyzvvk` unchanged** |
| Region | `sa-east-1` nano |
| Plans | Both orgs **Free** (“Upgrade from the Free plan”) |
| API URL | `https://djxulqyuafhihmuyzvvk.supabase.co` (health still 401) |

`PROD_ORG_TRANSFER=PASS`  
`PROD_PROJECT_REF_PRESERVED=PASS`  
`PROD_ENDPOINTS_PRESERVED=PASS`  
`STAGE_ORG_PRESERVED=PASS` · `STAGE_PROJECT_PRESERVED=PASS`

Observed org-list lag briefly showed stale dual listing; final Dashboard state is isolated as above.

---

## 6. Post-transfer security / Auth

| Control | Status |
|---------|--------|
| Allow new users to sign up | **OFF** |
| Google / Azure providers | **Disabled** |
| Edge Functions | still empty (no unexpected deploy) |
| Migrations | none executed this sprint |
| Stripe Live | not touched |
| Public PROD FE | not deployed |

`PROD_AUTH_PRESERVED=PASS` · `NO_PUBLIC_SIGNUP=PASS` · `NO_PROD_DEPLOY=PASS`

---

## 7. GitHub reconnect (safe)

Reconnected under **Both Production**:

| Field | Value |
|-------|-------|
| Repo | `ruanlima-devops/both-calendar-sync` |
| Working directory | `.` |
| Deploy to production | **OFF** (default was ON — explicitly disabled before Enable) |
| Toast | “GitHub connection updated” |
| Org Integrations (dest) | Both PROD Connected a few seconds ago |
| Org Integrations (source) | Both STAGE Connected 3 months ago only |

`PROD_GITHUB_RECONNECTED=PASS`  
`NO_PRODUCTION_DEPLOY=PASS`  
`STAGE_GITHUB_UNCHANGED=PASS`

---

## 8. Differential audit (intended changes only)

| Item | Drift |
|------|-------|
| PROD organization | source → Both Production |
| PROD GitHub | disconnect → reconnect (deploy still OFF) |
| STAGE | unchanged org + GitHub |
| Plans / cost | Free / USD 0 |
| Ref / region / Auth gates | unchanged |

---

## 9. Remaining / next

1. Org-scoped Management API tokens: recreate scoped to `ufxaefwnhwzxafvajsfg` if any were source-only.  
2. Paid Scenario C cutover (Pro + Custom Domain) still requires separate PO approval.  
3. Do **not** enable Deploy to production on PROD GitHub without an explicit release gate.  
4. OAuth clients / secrets / internal PROD deploy remain later sprints.

---

## Gates summary

| Gate | Value |
|------|-------|
| SCENARIO_C_ORGANIZATION_ISOLATION | **PASS** |
| SOURCE_ORG_PLAN | FREE |
| TARGET_ORG_PLAN | FREE |
| NO_UNAPPROVED_COSTS | PASS |
| NO_PLAN_UPGRADE | PASS |
| NO_CUSTOM_DOMAIN_ACTIVATION | PASS |
| NO_SECRET_EXPOSURE | PASS |
