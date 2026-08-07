# Multi-Site WMS ↔ SAP Business One Reconciliation Platform

A production SQL Server Reporting Services (SSRS) platform that reconciles warehouse
management system (WMS) inventory against SAP Business One ERP records across
**14 distribution sites** for a multi-state grocery distribution operation.

The core problem this solves: the WMS and the ERP are separate systems on separate
database engines. They disagree. When they disagree, inventory is wrong, orders ship
short, and month-end close is blocked. These reports find the disagreements, quantify
them, and put them in front of operations staff every morning.

| | |
|---|---|
| **Reports** | 136 |
| **Shared datasets** | 299 |
| **Shared data sources** | 49 definitions across 8 logical sources |
| **Site projects** | 14 |
| **Target platform** | SSRS 2016 (`TargetServerVersion=SSRS2016`) |
| **Backends** | SAP Business One on SAP HANA (ODBC), SQL Server (WMS + statistics) |

---

## Why this is non-trivial

### 1. The two systems cannot be joined in SQL

SAP B1 lives on SAP HANA, reached through ODBC DSNs. The WMS lives on SQL Server.
There is no linked server and no federation layer — a single `SELECT` cannot span both.

The platform solves this **in the report layer**: each report pulls one dataset per
system, then reconciles them with SSRS `Lookup()` / `LookupSet()` expressions against a
shared key (typically `ItemCode` + `WhsCode`). **57 of 136 reports** use this pattern.

```
   ┌──────────────────┐         ┌──────────────────┐
   │  SAP B1 / HANA   │         │   WMS / MSSQL    │
   │  OIBT OITW OITM  │         │  stock, location │
   └────────┬─────────┘         └────────┬─────────┘
            │ ODBC DSN                   │ native SQL
            ▼                            ▼
      ┌───────────┐                ┌───────────┐
      │ Dataset A │                │ Dataset B │
      └─────┬─────┘                └─────┬─────┘
            └────────────┬───────────────┘
                         ▼
             Lookup(ItemCode) in RDL
              variance / exception rows
```

This is the honest engineering constraint of the environment, and the reconciliation
logic is the substance of the repo.

### 2. One report definition, fourteen sites

Sites do not each get a hand-maintained copy of the same logic. Reports are
parameterized on warehouse (`WhsPrefix`, `WhsCode`, `WHID`) — `WhsPrefix` alone drives
**31 report parameters** — so a single definition serves every distribution center and
a new site is a deployment target, not a rewrite.

### 3. Shared datasets over copy-paste

**116 of 136 reports** consume shared datasets (`.rsd`) rather than embedding query
text. When a SAP B1 batch-inventory rule changes, it changes in one dataset, not in
forty reports.

---

## Repository layout

```
.
├── Sales Report.sln              MSBuild solution — all 14 site projects
├── <SITE>/
│   ├── <SITE>.rptproj            per-site deploy target + config
│   ├── *.rdl                     report definitions
│   ├── *.rsd                     shared datasets (query + field metadata)
│   └── *.rds                     shared data source references
├── docs/
│   ├── ARCHITECTURE.md           data flow, reconciliation pattern, source map
│   ├── CONFIGURATION.md          placeholder → real value setup
│   ├── REPORT-CATALOG.md         all 136 reports, generated from source
│   └── SANITIZATION.md           exactly what was removed and why
└── .gitignore
```

### Site projects

| Project | Reports | Datasets | Reconciliation reports |
|---|---:|---:|---:|
| WH1 | 19 | 31 | 7 |
| WH2 | 17 | 33 | 8 |
| WH7 | 14 | 26 | 6 |
| WH3 | 13 | 25 | 6 |
| WH4 | 13 | 25 | 6 |
| WH5 | 13 | 25 | 6 |
| WH6 | 13 | 25 | 6 |
| WH8 | 13 | 25 | 6 |
| SCM Report | 7 | 10 | 1 |
| Services | 6 | 7 | — |
| CO3 | 3 | 13 | 3 |
| Logistics | 3 | 9 | 2 |
| PORTAL | 1 | 1 | — |
| CO2 ACCT | 1 | 1 | — |

---

## What the reports do

**Inventory reconciliation** — `Stock_Comparison_Qty`, `*_ITR`, `WMS_LIVE_STOCK`,
`3PL_Inventory`. Compares SAP B1 on-hand (`OITW.OnHand`) and batch-level stock
(`OIBT.Quantity`) against WMS live stock, surfacing per-item variance by warehouse.

**Shipping & receiving control** — `Shipping_Recon-7`, `In_Reconcillation-7`,
`Shipping_Report`, `BO_OUT_REPORT`. Reconciles deliveries (`ODLN`/`DLN1`) and goods
receipts (`OPDN`/`PDN1`) against WMS movement, on a rolling 7-day window.

**Expiration & lot control** — `Inbound_ExpireDate`, `Exp_by_Floor`, `ExpFloor`.
Batch/serial expiry tracking through `OIBT`, `OBTN`, `OSRN` — the reports that stop
expired product from being picked.

**Exception & hygiene** — `Hold_Item`, `Hold Item Comparison`, `Unallocated`,
`Unavailable Location`, `*_Empty_Location`. Operational cleanup queues.

**Order flow** — `CO1_WMS_Order`, `CO2_WMS_Order`, `WMS_TR_SO`. Sales orders
(`ORDR`/`RDR1`) and inventory transfer requests (`OWTQ`/`WTQ1`) against WMS fulfilment.

### SAP B1 surface actually used

`OITM` (item master, 176 refs) · `OWTQ`/`WTQ1` (transfer requests, 144) · `OITW`
(warehouse stock, 68) · `ORDR`/`RDR1` (sales orders, 128) · `OWTR`/`WTR1` (transfers,
114) · `ODLN`/`DLN1` (deliveries, 90) · `OPOR`/`POR1` (purchase orders, 66) ·
`OPDN`/`PDN1` (goods receipt PO, 66) · `OSRN`/`SRI1` (serial/batch, 97) · `OIBT`
(batch inventory, 45) · `OINV`/`INV1` (invoices, 40) · `OITB` (item groups, 41) ·
`ORPD`/`RPD1` (returns, 30)

---

## Building and deploying

Requires **Visual Studio 2022** with *Microsoft Reporting Services Projects* extension,
or `Microsoft.SqlServer.ReportingServices` MSBuild targets.

```powershell
# open the full solution
start "Sales Report.sln"

# or build one site
msbuild "WH1\WH1.rptproj" /p:Configuration=Release
```

Deployment targets are per-project in each `.rptproj`. Configure connection endpoints
before first deploy — see [docs/CONFIGURATION.md](docs/CONFIGURATION.md).

---

## Sanitization

This is a scrubbed public mirror of a system running on a private network. All
infrastructure endpoints are replaced with named placeholders
(`SQLSERVER-HOST`, `REPORT-SERVER`, `STATS-SQL-HOST`), and all cached result sets,
credential stores, build output, and IDE state were removed before the first commit —
no rewritten history, because none of it was ever committed.

Report logic, SQL, and structure are unmodified. Full detail in
[docs/SANITIZATION.md](docs/SANITIZATION.md).

## License

[MIT](LICENSE)
