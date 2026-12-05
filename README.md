<p align="center">
  <img src="./assets/crm.svg" alt="Aether CRM" width="96">
</p>

<h1 align="center">Aether CRM</h1>

<p align="center">
  <strong>Leads, deals, customers, activities, SLA, campaigns and reporting, with one identity per person and a pipeline history that is never rewritten.</strong><br>
  12 plugins on the Aether platform. Start with the pipeline, add the rest as you grow.
</p>

---

## Why teams choose it

| | |
|---|---|
| **One identity per contact** | Leads, deals and customers link to `party` from the base workspace. CRM never keeps a second contact or organisation store. |
| **A pipeline history you can show** | Every stage entry, conversion, win, loss and reopen is an append-only `pipeline_event`. The current stage is only a pointer. |
| **Explicit close paths** | `win_deal`, `lose_deal`, `lose_lead` and `convert` close things. Terminal stages are not reachable by free stage edits. |
| **Safe retries** | Converting a lead is idempotent: by default it returns the deal that already exists, with options to create another. |
| **Clean hand-off to selling** | A won deal emits `deal_won`. Quotations and orders live in `erp_selling`. |
| **Modular** | Three phases of plugins. Install only the ones you need. |

## What it covers

**Identity and pipeline (phase A)**
Sources, industries, lost reasons, tags, territories, teams, pipelines and stages. A customer 360 view over `party`. Leads with convert to deal, deals with lines and win, lose and reopen, and tasks, meetings and call activities.

**Response and channels (phase B)**
Response-time SLA policies and first-response clocks, a call log, and email or messaging threads on leads and deals.

**Growth and targets (phase C)**
Campaigns with UTM attribution, inbound forms that create leads or deals, team and rep quotas against won revenue, and funnel, conversion and stage-duration metrics.

## The plugins (12)

### Phase A: identity and pipeline

| Plugin | What it does | Design |
|---|---|---|
| [`crm`](./crm) | Sources, industries, lost reasons, tags, territories, teams, pipelines, stages, `pipeline_event` | [design](./crm/docs/design.md) |
| [`crm_customer`](./crm_customer) | Customer 360 overlay on `party`: segment, owner, territory, lifecycle | [design](./crm_customer/docs/design.md) |
| [`crm_lead`](./crm_lead) | Unqualified prospects and idempotent convert to deal | [design](./crm_lead/docs/design.md) |
| [`crm_deal`](./crm_deal) | Opportunities, lines, win, lose and reopen | [design](./crm_deal/docs/design.md) |
| [`crm_activity`](./crm_activity) | Tasks, meetings and call activities | [design](./crm_activity/docs/design.md) |

### Phase B: response and channels

| Plugin | What it does | Design |
|---|---|---|
| [`crm_sla`](./crm_sla) | Response-time policies and clocks | [design](./crm_sla/docs/design.md) |
| [`crm_call`](./crm_call) | Phone call records linked to parties, leads and deals | [design](./crm_call/docs/design.md) |
| [`crm_comms`](./crm_comms) | Email and messaging threads on leads and deals | [design](./crm_comms/docs/design.md) |

### Phase C: growth and targets

| Plugin | What it does | Design |
|---|---|---|
| [`crm_campaign`](./crm_campaign) | Campaigns and UTM attribution | [design](./crm_campaign/docs/design.md) |
| [`crm_intake`](./crm_intake) | Inbound forms and website-to-lead (or deal) creation | [design](./crm_intake/docs/design.md) |
| [`crm_target`](./crm_target) | Team and rep quotas versus won revenue | [design](./crm_target/docs/design.md) |
| [`crm_report`](./crm_report) | Pipeline funnels, conversion rates and stage-duration metrics | [design](./crm_report/docs/design.md) |

## Outside this workspace

| Concern | Where |
|---|---|
| Quotations and sales orders | [`erp_selling`](../erp/erp_selling), which listens for `crm_deal.deal_won` |
| Invoicing and general ledger | [Accounting](../accounting) |
| Helpdesk and appointments | Separate suites |

## Getting started

Load the base workspace first: `currency` → `country` → `party` → `company` → `number_sequence`, plus `calendar` before `crm_sla`.

```text
Phase A:  crm → crm_customer → crm_deal → crm_lead → crm_activity
Phase B:  crm_sla → crm_call → crm_comms
Phase C:  crm_campaign → crm_intake → crm_target → crm_report
```

`crm_lead` depends on `crm_deal` for convert, so load `crm_deal` before `crm_lead`. The members of the workspace are declared in [`workspace.toml`](./workspace.toml).

## Documentation

- **Design:** each plugin keeps its design next to its code, in `<plugin>/docs/design.md`.
- **Changes:** see [`CHANGELOG.md`](./CHANGELOG.md).

## Status

Version 0.1.0. Licensed under the Apache License 2.0, see [`LICENSE`](./LICENSE).
