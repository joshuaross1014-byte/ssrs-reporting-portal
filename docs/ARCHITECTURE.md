# Architecture

## Problem statement

Two systems of record hold inventory truth and disagree with each other:

- **SAP Business One** — the financial and procurement system of record. Runs on SAP
  HANA. Holds item master, warehouse on-hand, batch/serial records, and every
  document (orders, deliveries, receipts, transfers, invoices).
- **WMS** — the physical system of record. Runs on SQL Server. Holds what is actually
  on the floor: location, allocation state, hold status, live counts.

Divergence between them is normal and constant — a pick posted in WMS but not yet
posted in B1, a receipt keyed in B1 before it is putaway, a batch split at the rack.
The operational question is never *"do they differ?"* but *"which SKUs differ, by how
much, and which of those actually matter today?"*

## Constraint: no federated query layer

There is no linked server between HANA and SQL Server and no ETL warehouse unifying
them. B1 is reached over ODBC DSN; WMS over native SQL Server connections. A single
`SELECT` statement cannot span both engines.

Two options existed: build an ETL layer, or reconcile at the presentation tier. The
reporting platform reconciles at the presentation tier — no new infrastructure to
operate, and reports read live state instead of last night's snapshot.

## The reconciliation pattern

Each reconciliation report declares one dataset per system and joins them inside the
RDL using SSRS `Lookup()` / `LookupSet()`:

```
Dataset "B1_Stock"     →  SAP B1 / HANA via ODBC
Dataset "WMS_Stock"    →  WMS / SQL Server

Tablix row (bound to WMS_Stock):
  ItemCode      = Fields!ItemCode.Value
  WMS Qty       = Fields!Qty.Value
  B1 Qty        = Lookup(Fields!ItemCode.Value,
                         Fields!ItemCode.Value,
                         Fields!Total_Qty.Value,
                         "B1_Stock")
  Variance      = WMS Qty − B1 Qty
```

Applied in **57 of 136 reports**.

**Trade-offs, stated plainly.** `Lookup()` is an in-memory hash join executed on the
report server, so both datasets are fully materialized per render. This is acceptable
here because warehouse-scoped result sets are bounded — queries filter by `WhsCode`
before returning — but it does not scale to unbounded cross-site extracts, and that
boundary is why reports are parameterized per warehouse rather than run enterprise-wide.

### Representative B1 stock query

The B1 side must union two different stock models, because item behaviour differs by
whether the item is batch/serial managed:

```sql
-- batch-managed items: sum batch-level quantities
SELECT T0."ItemCode", T1."ItemName",
       SUM(T0."Quantity") AS "Total_Qty", T0."WhsCode"
FROM   "SCHEMA"."OIBT" T0
INNER  JOIN "SCHEMA"."OITM" T1 ON T0."ItemCode" = T1."ItemCode"
WHERE  T0."Quantity" > 0 AND T0."WhsCode" = ?
GROUP  BY T0."ItemCode", T1."ItemName", T0."WhsCode"

UNION ALL

-- non-managed items: warehouse on-hand is authoritative
SELECT T0."ItemCode", T1."ItemName",
       T0."OnHand" AS "Total_Qty", T0."WhsCode"
FROM   "SCHEMA"."OITW" T0
INNER  JOIN "SCHEMA"."OITM" T1 ON T0."ItemCode" = T1."ItemCode"
WHERE  T1."ManBtchNum" = 'N' AND T1."ManSerNum" = 'N'
       AND T0."WhsCode" = ? AND T0."OnHand" > 0
```

Summing `OIBT` for a non-batch item yields nothing; reading `OITW.OnHand` for a
batch-managed item double-counts against batch detail. The `UNION ALL` with the
`ManBtchNum`/`ManSerNum` guard is what makes a single comparable stock figure.

Note the ODBC positional `?` parameters — HANA ODBC does not take named parameters,
so datasets declare ordered `DataSetParameter` entries instead.

## Multi-site model

Fourteen SSRS projects, one per site or business function, sharing report logic through
warehouse parameterization rather than duplication:

| Parameter | Reports | Role |
|---|---:|---|
| `WhsPrefix` | 31 | site/warehouse prefix filter — the main multi-site lever |
| `WhsCode` | 10 | specific warehouse code |
| `WHID` | 4 | warehouse id (WMS-side keying) |
| `ReceivingDate` | 8 | inbound window |
| `ShippingDate` / `PromisedDate` | 3 | outbound window |
| `FExpDate` / `TExpDate` | 2 | expiry range |

Each project's `.rptproj` carries its own `TargetReportFolder` and `TargetServerURL`,
so a site deploys independently without touching another site's published reports.

## Data sources

| Logical source | Type | Purpose |
|---|---|---|
| `SAPB1-CO1`, `SAPB1-CO3`, `SAPB1-CO2` | ODBC → SAP HANA | B1 company databases per entity |
| `HJ_WMS`, `HJ_MSS` | SQL Server | WMS live stock and movement |
| `SVC`, `SVC_TEST2` | ODBC | service/API layer, incl. integration log |
| `DataSource1` | SQL Server | statistics database |

Connection endpoints are placeholders in this repo — see [CONFIGURATION.md](CONFIGURATION.md).

## Shared dataset layer

299 `.rsd` shared datasets back 136 reports; **116 reports consume shared datasets**
rather than embedding query text. Query logic lives once and is versioned once — a
change to how B1 batch stock is summed propagates to every consuming report rather
than requiring a sweep through individual RDLs.

The remaining 20 reports embed queries where the logic is genuinely single-use.
