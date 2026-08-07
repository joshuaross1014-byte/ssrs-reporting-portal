# Sanitization

This repository is a scrubbed public mirror of a system that runs on a private
corporate network. This document records exactly what was removed and what was
changed, so the gap between this repo and the deployed system is auditable rather
than implied.

Sanitization was applied to a **copy**, before `git init`. Nothing sensitive was ever
committed, so there is no rewritten history and no dangling blobs in this repo.

## Removed entirely — never committed

| Artifact | Count | Why |
|---|---:|---|
| `*.data` | 150 files, 53 MB | SSRS dataset result caches. Contained **real business data** — live item codes, quantities, document numbers — and embedded `DOMAIN\user` account names of the engineers who last executed each report. |
| `*.rsuser` | 15 files | Per-user report project state containing a serialized `Microsoft.ReportDesigner.Project.CredentialsStore` with data source credential entries for three named user accounts. |
| `*.suo`, `*.wsuo` | 4 files | Visual Studio solution user options — binary IDE state, window layout, and cached per-user settings. |
| `.vs/` | 22 files | Visual Studio local state: SQLite databases, `.vsidx` search indexes, telemetry. |
| `bin/`, `obj/` | 1,071 files total (with the above) | Build output — 324 compiled copies of RDLs plus intermediate `.obj` artifacts. |
| `Sales Report.rar` | 1 file | Stray archive. |

**1,071 files excluded. 499 source files retained.**

The `.data` files were the material risk: they are OLE compound documents holding
actual query result sets, not schema. No amount of string replacement makes them
safe, so they were dropped wholesale and are blocked by [`.gitignore`](../.gitignore).

## Replaced — infrastructure endpoints

| Original | Replacement | Occurrences |
|---|---|---:|
| internal SQL Server IP | `SQLSERVER-HOST` | 22 |
| SSRS report server hostname | `REPORT-SERVER` | 10 |
| e-commerce ETL server hostname | `ECOMM-REPORT-SERVER` | 2 |
| statistics server FQDN | `STATS-SQL-HOST` | 1 |
| hardcoded device IP in a filter predicate | `0.0.0.0` | 1 |
| company-named SAP B1 UDT | `@ERP_AT_APILOG` | 1 |
| warehouse / site codes | `WH1` … `WH8` | all |
| SAP B1 company & ODBC DSN names | `CO1`/`CO2`/`CO3`, `CO*_LIVE`, `SVC_*` | all |
| Korean-language SQL comments | translated to English | ~20 |

The device IP appeared in a `WHERE IPAddress != '...'` exclusion in
`PORTAL/PORTAL_DIGI_WH2.rdl`. It is a business-logic exclusion, not an endpoint; it was
neutralized to `0.0.0.0`, which changes that report's filter behaviour. This is the
one place where scrubbing altered report semantics.

## Deliberately retained

- **All SQL and report logic** — queries, joins, `UNION ALL` guards, reconciliation
  expressions, grouping, and layout are unmodified. This is the substance of the work.
- **SAP B1 table and column names** (`OITM`, `OIBT`, `OITW`, `ORDR`, …) — these are
  standard SAP Business One schema objects, identical in every B1 installation
  worldwide. They are product schema, not proprietary information.
- **Data source `GUID`s** — SSRS-internal identifiers, meaningless outside the
  originating report server.

Site/warehouse codes, SAP B1 company names, and ODBC DSN names were **aliased** to
neutral tokens (`WH1`…`WH8`, `CO1`/`CO2`/`CO3`, `SVC_*`) rather than left as-is, so the
tree conveys structure without identifying the operator. Korean-language SQL comments
were translated to English; all query and report logic is otherwise unchanged.

## Credentials

No passwords, connection secrets, API keys, or tokens were found in any retained
source file. The deployed system authenticates via Windows Integrated Authentication
and machine-configured ODBC DSNs, so credentials were never stored in the `.rdl`,
`.rsd`, or `.rds` files. The only credential material in the original tree lived in
the `.rsuser` credential stores, which are excluded above.

## Verification

The retained tree was swept for hostnames, IPs, domain references, employee accounts,
and credential patterns after scrubbing:

```
pattern: <employer name + abbreviations> | <internal host prefixes>
         | <private IP ranges: 10.x / 192.168.x>
         | password | pwd= | secret | apikey | Persist Security
result:  0 matches across the retained source files
```

To re-verify:

```powershell
Get-ChildItem -Recurse -File |
  Select-String -Pattern 'password|pwd\s*=|secret|apikey|\b(?:\d{1,3}\.){3}\d{1,3}\b'
```

The only expected hit is the neutralized `0.0.0.0` filter noted above.
