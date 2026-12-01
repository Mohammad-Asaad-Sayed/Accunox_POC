<p align="center">
  <img src="Cloud_Posture_Banner.png" alt="Cloud Posture Dashboard — AccuKnox CSPM" width="100%">
</p>

# Cloud Posture Dashboard

<p align="center">
  <img src="Cloud_Posture_Badges.png" height="20" alt="3 screens · persona: cloud security lead · surface: console 1440px · option 01">
</p>

> Finds misconfigurations across AWS, Azure and GCP. **Ranks them by what is actually reachable.** Puts a name against each one. Proves it was fixed — with a scan, not a checkbox.

| | |
|---|---|
| **Scope** | 3 screens |
| **Persona** | Cloud security lead |
| **Surface** | Console, 1440px |
| **Deployment** | SaaS · in-cloud · air-gapped |

**AccuKnox CSPM · Design exercise · Option 01**

This is the Markdown edition of `Cloud_Posture_Dashboard_Wireframes.html`. Each screen is shown as a rendered frame, then described region by region with its real content, then annotated. Keep the `.png` files in the same folder as this file — GitHub renders the relative paths below.

## Contents

- [01 · How this answers the brief](#01--how-this-answers-the-brief)
- [02 · The problem](#02--the-problem)
- [03 · Who it is for](#03--who-it-is-for)
- [04 · Four rules the console follows](#04--four-rules-the-console-follows)
- [05 · The three screens](#05--the-three-screens)
  - [Screen 01 — Posture overview](#screen-01--posture-overview)
  - [Screen 02 — Findings, filter and group](#screen-02--findings-filter-and-group)
  - [Screen 03 — Finding detail and remediation](#screen-03--finding-detail-and-remediation)
- [06 · Prioritisation](#06--prioritisation)
- [07 · Success metrics](#07--success-metrics)
- [08 · Build plan](#08--build-plan)

---

---

## 01 · How this answers the brief

Four criteria were given. Each one is answered by a specific part of this document, not by a claim.

| Criterion | Position | Evidence |
|---|---|---|
| **Clarity of problem understanding** | §02 | A findings problem is a decision problem. Severity is a property of the rule; exposure is a property of your environment. |
| **Simplicity and flow of design** | §05 | Three screens, one question each. Every screen answers its question and hands the next one over. None needs a fourth. |
| **Quality of reasoning behind prioritisation** | §06 | Six things in v1. Five in v1.1. Four later. Four cut on purpose — and the cut list is argued, not implied. |
| **Practicality and originality** | §08 | Built on telemetry you already collect. The original part is exposure ranking and scan-verified closure — not another scanner. |

---

## 02 · The problem

**Every CNAPP finds the same misconfigurations.** The difference is what the console asks a human to do at 9am.

A team running nine accounts across AWS, Azure and GCP opens a console that reports **2,412 open misconfigurations, 312 of them critical.** Most are noise. A handful are catastrophic. Nothing on the screen separates them.

So the work leaves the product. Export a CSV. Sort by severity. Work out which account is production. Guess the owning team from a resource name. Ask in Slack. The finding sits in a spreadsheet until someone remembers it, and when an auditor asks for proof the bucket was closed, the answer is a thread.

Severity is a property of the rule. Exposure is a property of your environment. **Only one of them tells you what to fix first.** The cost is not the tooling — it is 90 minutes a day of senior engineering time, and real exposure that stays open because it looked like the other 2,399 rows.

| Today | With this design |
|---|---|
| 1. Open 2,400 findings, sorted by severity | 1. Open on a ranked five, with reasons |
| 2. Export to CSV, sort by hand | 2. Filter by account, owner, exposure |
| 3. Guess which account is production | 3. Group by the lens you think in |
| 4. Guess the owning team | 4. Assign in one click, SLA starts |
| 5. Ask in Slack, wait | 5. Auto-verify on next scan |
| 6. **No record of the fix** | 6. Audit trail writes itself |

> **Stated narrowly:** in under sixty seconds, answer *how exposed are we, where is it, and what do I fix first* — then make assign, fix and verify take one screen instead of four.

---

## 03 · Who it is for

One primary persona drives every layout decision. Two secondary personas use the same surfaces with different defaults.

### Priya, 31 — Cloud Security Lead

| | |
|---|---|
| Company | Fintech, 900 people |
| Team | 4 engineers |
| Estate | 9 accounts / 3 clouds |
| Open findings | 2,412 |
| Measured on | MTTR, audit |
| Frameworks | SOC 2, ISO 27001 |

**What she has to get done**

- Clear the daily queue without reading every row
- Hand work to the team that owns the account, with a deadline
- Show the CISO a number going down, not a count going up
- Produce audit evidence for a control without a scramble

**What stops her**

- Severity labels that ignore whether anything is reachable
- No owner on 40% of findings — the biggest time sink
- No view of what changed since yesterday
- Fixes that quietly regress, with nobody told

> "I don't need another chart of how many things are wrong. I need to know which four things, in which account, and whose job it is."

### Secondary personas

**Rahul, platform engineer.** Gets 5–10 assigned findings a week and never opens the main console. He needs a filtered link to only his accounts, the exact resource, the fix, and a "mark fixed" he trusts will be verified.
*Design consequence: every view is a URL with filters baked in.*

**CISO and auditor.** Read-only, quarterly. Needs trend, SLA adherence and the exception register — not the queue.
*Design consequence: one read-only role, one exportable summary, exceptions always visible rather than hidden.*

---

## 04 · Four rules the console follows

These decided most of the layout, so they are stated before the wireframes.

1. **Rank by exposure, not severity.** A "high" on an idle dev bucket ranks below a "medium" that is internet-facing and touches PII. Order is the product.
2. **Every finding carries an owner.** Owner resolves from account tags, falls back to account owner. "Unassigned" is a loud state, never a blank cell.
3. **Time is a filter, not a chart.** Default scope is "since your last visit". What changed beats what exists.
4. **Answer first, evidence second.** Three levels: overview, grouped list, single finding. Plain English before JSON, always.

---

## 05 · The three screens

Low-fidelity by intent — the annotations carry the argument, not the pixels. Numbered pins in the HTML frames match the notes under each screen here.

### Screen 01 — Posture overview

*"What is exposed right now?" · default landing*

![Screen 01 — Posture overview](Cloud_Posture_Screen-01_Overview.png)


**Top bar** — AccuKnox mark, workspace `acme-fintech / prod`, tabs: Overview (active) · Findings · Compliance · Assets · Settings. Search, alerts, avatar.

**Scope bar** — `All clouds ▾` `Prod` `Non-prod` `9 accounts ▾` `Since last visit ▾` · *last scan 14 min ago*

**KPI row**

| Tile | Value | Sub-line |
|---|---|---|
| Critical exposure (hero, red) | **37** | +6 since last visit · 12 internet-facing · 5 reach a data store |
| Median time to fix | **9.2d** | −1.4d vs last month · target 3d · green sparkline |
| Open > 30 days | **214** | of 2,412 open · 61 unassigned · red sparkline |
| Scan coverage | **96%** | of 18,400 resources · agentless · 2 accounts stale |

**Main panel — "Fix these first"** *(explainable ranking · exposure, not count · link: All 37 →)*

| # | Finding | Exposure tags | Blast radius | Owner | Age | Action |
|---|---|---|---|---|---|---|
| 1 | Public S3 bucket holds customer KYC documents | internet-facing · PII store · 1.2M objects | 2 accounts | Data Platform | 4d | **Assign** |
| 2 | Admin role assumable by any EC2 instance | privileged · no MFA | 1 account | Platform | 9d | Assign |
| 3 | SSH open to 0.0.0.0/0 on production bastion | internet-facing · 22/tcp | 3 accounts | Growth | 11d | Assign |
| 4 | Unencrypted RDS snapshot shared to external account | cross-account · data store | 1 account | Data Platform | 2d | Assign |
| 5 | Public container registry image contains a live API key | internet-facing · secret exposed | 1 account | **Unassigned** | 6d | Assign |

**Trend chart** — 30-day open criticals, stacked AWS / GCP / Azure, with a vertical marker at "deploy freeze ended".

**Right rail**

| Panel | Content |
|---|---|
| Since your last visit (Mon 09:12) | +6 new critical exposures · −11 fixed & verified · !2 regressed after fix · 3 exceptions expiring this week · 1 new account connected |
| Ownership load (critical open) | Platform 12 · **Unassigned 9** · Data Platform 8 · Growth 5 · In progress 3 |
| Compliance drift (SOC 2) | CC6.1 94 · CC7.2 88 · A1.2 71 |

**Annotations**

1. **One hero number, and it is not "total findings".** Critical *exposure* counts only what is actually reachable or privileged — 37 of the 312 severity-critical findings survive that filter. The sub-line splits it into the two facts that change urgency, so the number reads without a drill-down.
2. **MTTR sits on the overview because it is the number the CISO asks for.** A count can be argued with; a trend line against a target cannot. The sparkline answers "are we getting better" without a click.
3. **"Open > 30 days" makes neglect visible.** Backlog rot is the real failure mode of a posture tool. Shown as a count against total, with the unassigned slice called out.
4. **Default scope is "since your last visit", not "last 7 days".** The real question on opening the console is *what changed while I was away*. Scope chips stay visible and removable — no hidden query state.
5. **The list is a ranked queue, not a report.** Five rows, each stating the reason it ranks (exposure tags), the blast radius, the owner, the age, and the one action. Grouping by rule would show 37 identical rows; grouping by *what is actually wrong* shows 37 decisions.
6. **A changelog replaces a notification feed.** New, fixed, regressed, expiring — four states that map to four actions. Regressions surface here because they are the most expensive silent failure.
7. **Ownership load is a routing tool.** It shows where the queue is stuck and which findings have nobody on them. Unassigned is painted in the critical colour on purpose — it is the state that stalls everything downstream.

**Deliberately absent:** no pie charts, no compliance gauge, no per-cloud tabs. Cloud is a filter, not a navigation model — the user thinks in accounts and owners, not vendors.

---

### Screen 02 — Findings, filter and group

*"Where is it, and whose is it?"*

![Screen 02 — Findings, filter and group](Cloud_Posture_Screen-02_Findings.png)


**Layout** — saved-views rail on the left, filter bar across the top of the result area, grouped table beneath, bulk action bar pinned to the bottom.

**Saved views rail**

| View | Count |
|---|---|
| **My queue** (active) | 12 |
| Prod criticals | 37 |
| Unowned > 7d | 9 |
| SOC 2 · CC6.1 | 88 |
| Accepted risk | 23 |
| Fixed this week | 41 |

Accounts: `aws-prod-payments` 64 · `aws-prod-data` 38 · `gcp-prod-core` 21 · `azure-prod-web` 17

**Filter bar** — chips: `Severity: Critical ×` `Env: Prod ×` `Exposure: internet-facing ×` `Age > 7d ×` `+ Add filter ▾`
**Group by** — Account · Owner · **Attack path** (active) · Rule · Control

**Result table** *(grouped by attack path; each group header carries a count and a 7-segment risk bar)*

**Internet → public data store** — 14 findings

| | Finding | Resource / account | Owner | Age | SLA |
|---|---|---|---|---|---|
| ☑ | **Public S3 bucket holds KYC documents** · PII · 1.2M objects | `acme-kyc-prod` / aws-prod-data | Data Platform | 4d | −1d |
| ☑ | **Public GCS bucket, no org policy block** · internal docs | `acme-docs-public` / gcp-prod-core | **Unassigned** | 13d | −6d |
| ☑ | **Public RDS read replica, no TLS required** | `payments-replica-2` / aws-prod-payments | Payments | 2d | 4d left |
| ☑ | **OpenSearch domain allows anonymous access** · index exposed | `search-prod-eu` / aws-prod-core | Platform | 18d | −11d |

**Privileged identity path** — 9 findings

| | Finding | Resource / account | Owner | Age | SLA |
|---|---|---|---|---|---|
| ☐ | **Admin role assumable by any EC2 instance** · no MFA | `role/app-runtime` / aws-prod-core | Platform | 9d | −2d |
| ☐ | **Service account key older than 365 days** · rotation | `sa-deployer@acme` / gcp-prod-core | Data Platform | 6d | 1d left |

**Network exposure, no data path** — 11 findings

| | Finding | Resource / account | Owner | Age | SLA |
|---|---|---|---|---|---|
| ☐ | **SSH open to 0.0.0.0/0 on production bastion** | `sg-0a41…` / aws-prod-web | Growth | 11d | −4d |

**Bulk bar** — *4 selected · across 3 accounts* → `Assign` `Snooze…` `Create Jira` **`Fix 4 with one change`**

**Annotations**

1. **Saved views are the navigation.** A security lead does not explore — she repeats six jobs every week. Each view is a URL, so "Unowned > 7d" can be pasted into a standup doc and stay live. The account list doubles as a scope jump.
2. **Filters are chips, never a query builder.** Every active filter is visible, named and individually removable — the single biggest usability failure in security consoles is a hidden filter the user forgot. "Add filter" opens a typed list, not a blank expression box.
3. **Group-by is the primary interaction, not a settings toggle.** Five lenses on one dataset: account (what infrastructure), owner (who do I chase), attack path (what is the risk), rule (what is the misconfiguration), control (what the auditor wants).
4. **Groups are named by what is wrong, not by the rule ID.** "Internet → public data store" is a sentence an engineer can act on; `s3-bucket-public-read-prohibited` is not. Each header carries a 7-segment risk bar so scanning down the list is a glance, not a read.
5. **Bulk actions appear only on selection**, so the default screen stays quiet. Snooze demands a reason and an expiry — the only way a queue stays honest. "Fix 4 with one change" appears when the selection shares a single remediation, which is the common real case.

**Empty state matters here:** when filters return nothing, the screen says *"Nothing matches — this scope is clean"* and echoes the active chips back, so a clean result is never mistaken for a broken filter.

---

### Screen 03 — Finding detail and remediation

*"What exactly do I change, and did it work?"*

![Screen 03 — Finding detail and remediation](Cloud_Posture_Screen-03_Detail.png)


**Header** — breadcrumb `Findings / Internet → public data store / S3-0021`
Tags: `Critical` `internet-facing` `PII store` … status `Triaged`
**Public S3 bucket holds customer KYC documents**
`acme-kyc-prod` · aws-prod-data (123456789012) · first seen 27 Nov · last seen 14 min ago

**Left column**

*Why this matters* — the attack path, five nodes, broken one highlighted:

`internet` → `ALB :443` → `ec2 role s3:*` → **`bucket: public-read`** → **`1.2M objects · KYC`**

> The bucket policy grants `s3:GetObject` to `*`. The bucket name is discoverable from the public app's JavaScript bundle, so nothing has to be guessed. Contents match the `kyc/` prefix pattern — passports and address proofs.

*Evidence* — tabs: **Bucket policy** · ACL · Sample object

```json
{
  "Effect": "Allow",
  "Principal": "*",          ← the problem
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::acme-kyc-prod/*"
}
```

*Fix — policy as code* — tabs: **Terraform** · CLI · Console

```hcl
resource "aws_s3_bucket_public_access_block" "kyc" {
  bucket                  = "acme-kyc-prod"
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

**Same rule in 14 other resources.** 11 in this account, 3 in aws-prod-core. Fix all in one change →

*History*

| | |
|---|---|
| 27 Nov | Detected on first scan after account onboarding |
| 28 Nov | Triaged by Priya S. — confirmed, not a false positive |
| 29 Nov | Assigned to Data Platform, SLA 3 days |

**Right column**

Status: New → Triaged → **Assigned · Data Platform** → Fix in progress → Verified by scan → Closed

| Field | Value |
|---|---|
| Owner | Rahul S. · Data Platform |
| SLA | Overdue by 1 day |
| Blast radius | 1.2M objects · PII |
| Ticket | SEC-4471 ↗ |
| Framework | SOC 2 CC6.1 · ISO A.8.20 |

*Verification* — **Auto-verify armed.** Next scan in 3h 42m. The finding closes only when it is absent for two consecutive scans. → `Mark fixed & rescan` `Assign…`

*Not fixing it?* — Accept risk needs an approver, a reason and an expiry date. It lands in the exception register and on the CISO view. → `Request exception` `False positive`

*Activity* — Rahul: "Confirmed, starting the fix" (2h) · Priya: "Assigned to Data Platform" (2d)

**Annotations**

1. **The attack path replaces the JSON as the first thing you see.** Five nodes, plain words, the broken one highlighted. This is what makes a finding legible to someone who is not a cloud specialist, and it ends the "is this actually a problem?" conversation.
2. **Evidence is shown, not linked.** The offending line is marked inline. An engineer should not have to open the cloud console to check that the tool is right — that trust gap is where most triage time goes.
3. **The fix is copy-pasteable in the form the team already uses.** Terraform first, then CLI, then a console deep-link. Built from the resource's own metadata, not free text.
4. **"Same rule in 14 other resources" is the leverage moment.** One change, fifteen findings closed. Without it the queue never catches up — 2,400 findings is mostly 40 rules repeated.
5. **Auto-verify closes the loop.** "Mark fixed" is a claim; two clean scans is evidence. It is also what makes the audit trail real — every closure has a scan behind it.
6. **Exceptions are first-class and expiring**, with an approver and a reason — not a dismiss button. Dismissal is how posture consoles quietly become wrong. Expiring exceptions reappear in the changelog on screen 1.

---

### The flow

| Screen | Question | What happens |
|---|---|---|
| **01** | "How exposed are we, and what changed?" | Answer in ten seconds. Act on the top five. |
| **02** | "Where is it, and whose is it?" | Re-cut the same list by owner or account. Assign in bulk. |
| **03** | "What exactly do I change, and did it work?" | Fix, verify, close. Fix the other fourteen at once. |

---

## 06 · Prioritisation

Ranked by **how often the job happens, against what it costs when it fails.** Triage is daily and unassisted today, so it ships first. Everything that only pays off once the loop works ships second.

### P0 · v1 — 6 things

| Item | Why |
|---|---|
| Exposure-based ranking | The reason the screen exists |
| Multi-account scope + chips | No filter, no product |
| Owner resolution from tags | Unblocks assignment |
| Group by owner / account | The two questions asked daily |
| Status workflow + auto-verify | Makes closures real |
| "Since last visit" changelog | The reason to open daily |

*Without these six the screen is a prettier list. Each one removes a step that today happens in a spreadsheet.*

### P1 · v1.1 — 5 things

| Item | Why |
|---|---|
| Saved views + shareable URLs | Cheap, high repeat value |
| Bulk remediation ("fix 14") | The biggest MTTR lever |
| Compliance control lens | Unlocks the audit job |
| Jira / ServiceNow sync | Meets teams where they work |
| Exceptions with expiry | Needed before P0 is trustworthy |

*High value, but each needs a data dependency that is not in the first build — rule-to-control mapping, ticket APIs.*

### P2 · later — 4 things

| Item | Why |
|---|---|
| Full attack-path graph | v1 approximates with grouping |
| Auto-fix pull requests | High trust bar, needs P1 first |
| Regression / drift alerts | Needs history depth |
| Weekly digest to Slack | Push beats pull eventually |

*Valuable, but they optimise a loop that has to work before it can be automated.*

### Cut on purpose — 4 things

| Item | Why |
|---|---|
| Custom query builder | Five lenses cover 90% |
| Configurable dashboard widgets | Nobody configures them |
| Compliance score gauge | A number without a decision |
| Per-cloud navigation | Vendor is a filter, not a place |

*Each one adds surface without removing a step from the weekly job.*

> **The one judgement call worth defending:** exposure ranking over severity ranking. Severity is what the scanner knows. Exposure is what the business feels. A "high" on an unreachable dev bucket has never woken anyone up at night; a "medium" that exposes passports ends a company. Ranking is the product.

---

## 07 · Success metrics

One north star, three outcome metrics, four adoption metrics, two guardrails. Baselines are the persona's estate, used as the design target.

| Metric | Type | Baseline | Target (90 days) | How it is measured |
|---|---|---|---|---|
| **% of critical exposures fixed within SLA** | North star | ~38% | 80% | Findings closed with a verified scan inside their SLA window, over all criticals created in the period. |
| **Median time to fix · critical** | Outcome | 9.2 d | ≤ 3 d | First seen to verified closed, median, critical severity only. |
| **Open findings older than 30 days** | Outcome | 214 | < 100 | Snapshot count against total open. Catches backlog rot that averages hide. |
| **Findings with no owner after 24h** | Outcome | 61 | < 10 | Created-at to first assignment. The clearest signal that owner resolution works. |
| Median triage time per finding | Adoption | ~90 s | < 30 s | Opening a finding to any status change. Instrumented, not self-reported. |
| Weekly active security engineers | Adoption | 2 of 4 | 4 of 4 | Any triage action in the week. If it is not used daily, the ranking is wrong. |
| Share of sessions using a saved view | Adoption | — | > 60% | Proves the six repeating jobs are modelled correctly. |
| Fixes closed with bulk remediation | Adoption | 0 | > 25% | Findings closed in a batch of three or more. Tells us whether "fix 14 at once" is the real lever. |
| Scan freshness | Guardrail | 96% | ≥ 96% | Must not regress. A stale console is worse than no console. |
| Exception rate on criticals | Guardrail | 6% | < 15% | If it climbs, the tool is being dismissed rather than used. Watch alongside the CISO view. |

Plus one qualitative check each quarter: five engineers shown the overview name the top three things to fix. If they disagree with the ranking, the ranking is the bug.

---

## 08 · Build plan

Bonus task — the work to take to an engineering kickoff, in dependency order. Sizes are rough t-shirt estimates for three engineers over a quarter.

| # | Work item | What it has to do | Size | Depends on |
|---|---|---|---|---|
| 1 | **Normalised finding schema** | One canonical record across AWS Security Hub / Config, Azure Defender and GCP SCC: resource id, cloud, account, org path, rule id, exposure class, first/last seen, owner, status, evidence ref, fingerprint. Reuse the existing CSPM ingest — do not add a second collector. | M | — |
| 2 | **Owner resolution service** | Pull account tags and cloud labels on a schedule, map to team, fall back to account owner, expose "unassigned" as a first-class state rather than a null. | S | 1 |
| 3 | **Exposure classifier** | Compute reachability (public IP, 0.0.0.0/0 rules, public bucket policy, anonymous access) and data-store sensitivity from resource type plus tag patterns. Needs a curated rules catalogue — about 40 mappings to start, hand-written, not inferred. | L | 1 |
| 4 | **Rollup / aggregation API** | Precomputed counts by account, owner, exposure class and age bucket, updated incrementally on ingest. Console p95 under 2s at 10k findings per account. | M | 1, 3 |
| 5 | **Per-user change watermark** | Store last-visit timestamp per user, diff the finding set against it, dedupe by fingerprint. Drives the changelog and the default scope on screen 1. | S | 1, 4 |
| 6 | **Status and exception service** | State machine New → Triaged → Assigned → In fix → Verified → Closed. Exceptions carry approver, reason, expiry and a scheduled re-open job. Every transition writes an audit event. | M | 1 |
| 7 | **Auto-verification** | On each scan, match by fingerprint and close only after two consecutive clean scans. Emit a "regressed" event if the fingerprint reappears later. | M | 6 |
| 8 | **Policy-as-code generator** | Templated Terraform and CLI output built from resource metadata — deterministic, reviewed templates, not free-text generation. Start with the 15 rules that carry most of the volume. | M | 1, 3 |
| 9 | **Grouping engine** | Cluster findings by resource-graph heuristics for v1 (shared bucket, shared role, shared security group), not a full graph database. The full attack-path engine is P2. | L | 3, 4 |
| 10 | **RBAC and SSO** | Viewer / analyst / admin, scoped per account, SSO with SCIM. The read-only CISO role must not see remediation actions. | S | 1 |
| 11 | **Ticket integrations** | Jira and ServiceNow create-and-sync, two-way status, idempotent on re-assignment. | M | 6 |
| 12 | **Air-gapped and self-hosted parity** | The console must render identically in SaaS, in-customer-cloud and air-gapped deployments: bundle fonts and icons, no CDN calls, no external telemetry. This is a day-one constraint, not a later port. | S | 4 |
| 13 | **Instrumentation** | Event schema for every metric in section 07, emitted from the frontend and the status service. Without it the targets are unmeasurable. | S | 6 |

### Open questions for the dev team

- **Source of truth.** Native cloud APIs, or the scanner we already run? It decides the schema and the latency budget.
- **Fingerprinting.** Can a finding be identified stably across scans, and across a resource rename? Everything downstream depends on it.
- **Tag hygiene.** If under 60% of resources are tagged, owner resolution needs a manual mapping UI in v1.
- **SLA clock.** Business hours or 24×7? It changes every overdue badge on the screen.
- **Retention.** Thirteen months for audit evidence, or export-only?

### Sequencing

Items 1–5 are the screen-1 release and ship alone: a ranked overview with owners and a changelog already beats today. Items 6–7 unlock screen 3 and the north-star metric. Items 8–9 unlock "fix 14 at once", which is where the MTTR curve actually bends. Three vertical slices, each behind a flag, each usable on its own.

**Biggest technical risk:** the exposure classifier (3). It is a product judgement encoded as code, and it needs a security engineer in the loop for the first 40 rules — not a data-science project.

---

*AccuKnox CSPM · Cloud Posture Dashboard · Option 01 · 3 screens, 1 job*
*Frames redrawable at 1440px on an 8pt grid*
