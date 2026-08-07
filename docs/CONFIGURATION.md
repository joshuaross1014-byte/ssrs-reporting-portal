# Configuration

Every infrastructure endpoint in this repo is a placeholder. Replace them with real
values before building or deploying. Nothing here requires code changes — only
connection and deploy configuration.

## Placeholder reference

| Placeholder | Appears in | Replace with |
|---|---|---|
| `SQLSERVER-HOST` | `*.rds`, `*.rdl` | WMS SQL Server instance (host or `host\instance`) |
| `STATS-SQL-HOST` | `PORTAL/PORTAL_DIGI_WH2.rdl` | statistics SQL Server (uses `\SQLEXPRESS`) |
| `REPORT-SERVER` | `*.rptproj` | SSRS report server hostname |
| `ECOMM-REPORT-SERVER` | `*.rptproj` | e-commerce SSRS report server hostname |

## 1. Shared data sources (`.rds`)

Each `.rds` holds a `ConnectString`. SQL Server sources look like:

```xml
<ConnectString>Data Source=SQLSERVER-HOST;Initial Catalog=AAD</ConnectString>
```

Replace `SQLSERVER-HOST` with your instance. To rewrite all of them at once:

```powershell
Get-ChildItem -Recurse -Include *.rds,*.rdl | ForEach-Object {
  $t = [System.IO.File]::ReadAllText($_.FullName)
  $t = $t.Replace('SQLSERVER-HOST', 'your-sql-host')
  $t = $t.Replace('STATS-SQL-HOST', 'your-stats-host')
  [System.IO.File]::WriteAllText($_.FullName, $t, (New-Object System.Text.UTF8Encoding $true))
}
```

## 2. ODBC DSNs

SAP B1 / HANA sources connect by DSN, not by endpoint:

```xml
<ConnectString>Dsn=CO1_LIVE</ConnectString>
```

These names must exist as **System DSNs** on both the development machine and the
report server. Create them with the SAP HANA ODBC driver (`HDBODBC`) pointing at your
B1 HANA instance and the appropriate company database.

DSNs referenced by this repo: `CO1_LIVE`, `CO2_LIVE`, `CO3_HOLDINGS`,
`SVC_PROD`, `SVC_TEST2`.

> Use a 64-bit System DSN for the report server. SSRS runs 64-bit; a User DSN or a
> 32-bit DSN will resolve in Visual Studio's preview and then fail after deploy —
> the most common cause of "works locally, breaks published."

## 3. Deployment targets (`.rptproj`)

Each project defines targets per configuration:

```xml
<TargetServerURL>http://REPORT-SERVER/Reports</TargetServerURL>
<TargetReportFolder>WH1</TargetReportFolder>
<TargetDatasetFolder>Datasets</TargetDatasetFolder>
<TargetDatasourceFolder>Data Sources</TargetDatasourceFolder>
<TargetServerVersion>SSRS2016</TargetServerVersion>
```

Set `TargetServerURL` to your report server. Note that `Debug` configurations point at
`http://localhost/reportserver`; verify `Release` before deploying.

`OverwriteDatasets` and `OverwriteDataSources` are `False` by default — deploys will
**not** clobber server-side data sources whose credentials were configured through
Report Manager. Keep this setting unless you intend to reset them.

## 4. Credentials

Reports carry no stored credentials. Configure authentication once per data source in
the SSRS web portal after the first deploy:

*Report Manager → Data Sources → \<source\> → Credentials* — typically Windows
Integrated, or stored credentials for unattended/subscription execution.

Scheduled subscriptions require **stored** credentials; integrated auth will not
survive an unattended render.

## Build

```powershell
msbuild "Sales Report.sln" /p:Configuration=Release      # all sites
msbuild "WH1\WH1.rptproj" /p:Configuration=Release   # one site
```

Requires Visual Studio 2022 with the *Microsoft Reporting Services Projects*
extension installed.
