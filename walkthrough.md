# Unified Reports ETL — Example Project Walkthrough

> Reference notes for navigating this project and for forking it into a new,
> code-isolated project that targets the same Oracle data warehouse. This
> Documentation is based on a working example using SSIS within the ministry tech stack.
> Date captured: 2026-07-29

---

## 1. What this project is

An **ETL (Extract, Transform, Load)** pipeline built with **SQL Server Integration
Services (SSIS)**. Its job: pull scheduling/statistics data out of the **PCSS**
SQL Server database and load it into an **Oracle** data warehouse (the "CSB DW")
so it can feed BC Stats reports.

```mermaid
flowchart LR
    A[PCSS SQL Server DB] -->|SSIS package extracts/transforms| B[FullPcssExportToOracle.dtsx]
    B -->|loads via Oracle Attunity connector| C[Oracle CSB Data Warehouse]
    D[SQL Agent Job] -->|schedules/runs| B
```

Key mental model: the `.dtsx` package is a **visual data-flow program** normally
edited in the Visual Studio SSIS designer (SSDT) — and in this project it is
**machine-generated from the source schema** by the tool under `tools/`, not
hand-authored.

---

## 2. Project structure and purpose of each area

| Area | Purpose |
|---|---|
| `SSIS/` | **The heart of the project.** The SSIS solution you deploy. |
| `SSIS/PCSS.Ssis.sln` | Visual Studio solution opened in SSDT. |
| `SSIS/PCSS.Ssis/FullPcssExportToOracle.dtsx` | The actual ETL package — the data-flow that reads source tables and writes to Oracle. |
| `SSIS/PCSS.Ssis/Project.params` | Project-level parameters (e.g. Oracle destination connection), overridable per environment. |
| `SSIS/PCSS.Ssis/PCSS.Ssis.dtproj` | SSIS project file. Targets `ProductVersion 14.0.3002.113` (SQL Server 2017 / SSDT 15.8). |
| `SSIS/build.xml` + `SSIS/DeploySsisProject.ps1` | MSBuild/PowerShell automation that compiles to an `.ispac` artifact and deploys it. |
| `SSIS-2008/`, `SSIS-2019/` | Alternate version-target copies of the same package. `SSIS/` is the primary/current one. |
| `SQL/` | Database-side deployment scripts (run on SQL Server, not part of the package). |
| `SQL/SsisSqlAgentJob-{Dev,Test,Prod}.sql` | Create the SQL Server Agent job that schedules/runs the `.dtsx` per environment. |
| `SQL/SsisConfigurationTable.sql`, `SQL/ETL_Configuration_Table.sql` | Set up the config table SSIS reads runtime settings from (connection strings, paths). |
| `DDL/` | The PCSS **source** schema (hundreds of `CREATE TABLE`/`VIEW` scripts). Reference for what the ETL reads; `*_VW` views are often the extract sources. |
| `PcssDataModel/`, `PcssDataModel-new/`, `PcssDataModel.dmd` | Data-model design artifacts documenting source→target mapping. Design docs, not executed code. |
| `tools/SSISPackageGenerator/` | C# utility that discovers source tables and **generates** the SSIS packages (handles SQL→Oracle type conversion). |
| `Scripts/` | BCP bulk-export batch files + generators — an alternate/bulk export path. |
| `setup/`, `readme.txt`, `install.txt` | Environment prerequisites. **Read first** — strict version requirements. |

### Navigate with intent

| I want to… | Go to |
|---|---|
| Change what data is extracted/transformed | `SSIS/PCSS.Ssis/FullPcssExportToOracle.dtsx` |
| Understand the source tables/columns | `DDL/` |
| Change connection strings / env config | `SSIS/PCSS.Ssis/Project.params`, `SQL/SsisConfigurationTable.sql` |
| Change the schedule / how it runs | `SQL/SsisSqlAgentJob-Dev.sql` |
| Build & deploy | `SSIS/build.xml`, `SSIS/DeploySsisProject.ps1` |
| Regenerate packages from a source schema | `tools/SSISPackageGenerator/` |
| Set up your machine | `readme.txt`, `install.txt`, `setup/` |

---

## 3. Environment prerequisites (the real gotcha)

SSIS here is **version-pinned**. Getting the environment right is the actual
prerequisite before anything builds or opens:

- Visual Studio 2017 targeting SQL Server 2016 (VS2019 does not work for the Oracle destination).
- SSDT 15.8.0 (`Microsoft SQL Server Integration Services Designer 14.0.3002.113`) — nothing higher.
- Oracle 19c client, both 32-bit and 64-bit.
- Microsoft Connectors v5.0 for Oracle and Teradata (Attunity).
- `OraOLEDB12.dll` registered (`regsvr32 OraOLEDB12.dll`).

Details are in `readme.txt`, `install.txt`, and `setup/Oracle Setup.txt`.

---

## 4. Forking into a new, code-isolated project (same Oracle target)

The one distinction that matters: everything is either **reusable pattern**
(keep) or **PCSS-specific generated artifact** (delete + regenerate). You never
hand-baseline the `.dtsx` — you delete it and re-run the generator against the
new source.

### Delete outright (source-specific content)

- `SSIS/PCSS.Ssis/FullPcssExportToOracle.dtsx` — regenerated artifact
- `DDL/` — dump of the PCSS **source** schema
- `PcssDataModel/`, `PcssDataModel-new/`, `PcssDataModel.dmd` — PCSS model design
- `SSIS-2008/`, `SSIS-2019/` — stale version variants
- `*.local` files and build outputs (`bin/`, `obj/`, `Build/`, `DeployedScripts/`, restored `packages/`)

### Keep but reset (the pattern)

- Build/deploy: `SSIS/build.xml`, `SSIS/DeploySsisProject.ps1`, `packages.config`, `.nuget/`
- DB templates: `SQL/SsisConfigurationTable.sql`, `SQL/ETL_Configuration_Table.sql`, `SQL/SsisSqlAgentJob-*.sql`
- The generator: `tools/SSISPackageGenerator/` — most valuable keep
- Environment docs: `setup/`, `readme.txt`, `install.txt`, `README.md`
- Repo config: `.editorconfig`, `.gitattributes`, `.gitignore`

### Isolation-critical identifiers (must change, not just keep)

Because both projects hit the **same catalog + same Oracle target**, they
collide unless you regenerate:

- New project/package **GUIDs** in `SSIS/PCSS.Ssis/PCSS.Ssis.dtproj` (project and package IDs).
- Rename `PCSS.Ssis` (folder / `.sln` / `.dtproj` / `.database`).
- New **Agent job name** + **UNC path** in `SQL/SsisSqlAgentJob-Dev.sql` (replace the existing deployment-share path).
- New catalog folder / project / job names in `SSIS/DeploySsisProject.ps1` (`$SsisFolderName`, `$ProjectName`, `$SqlAgentJobName`).

### Secrets not to inherit (scrub → parameterize)

- Plaintext Oracle credentials embedded in `SSIS/PCSS.Ssis/PCSS.Ssis.dtproj`.
- Plaintext SSIS catalog credentials in `SSIS/DeploySsisProject.ps1`.
- Hardcoded local output path in `tools/SSISPackageGenerator/Program.cs`.

### The subtle trap: data isolation ≠ code isolation

Sharing one Oracle destination means **table-name collision at the target** is
the real risk, not the code. If the new source has overlapping table names, the
generated `Load_[Table]` packages will write into the same Oracle tables. Decide
up front whether isolation should also mean a separate Oracle **schema/user** on
the same target — otherwise "code isolation" won't give you "data isolation."

### Suggested end state of the new repo

```
├─ SSIS/                       # kept scaffolding, renamed project, new GUIDs, empty package set
│  └─ <NewName>.Ssis/          # .dtproj/.sln/Project.params reset; no .dtsx yet
├─ SQL/                        # config-table + agent-job templates, renamed/repointed
├─ Scripts/                    # BCP templates (optional)
├─ tools/SSISPackageGenerator/ # unchanged engine; regenerate packages here
├─ setup/, readme.txt, install.txt   # env prerequisites (same target) kept
└─ README.md                   # retitled
   # DELETED: DDL/, PcssDataModel*/, SSIS-2008/, SSIS-2019/, *.local, build outputs
```

"Get to green" workflow: point the generator at the **new source**, output fresh
`Load_[Table].dtsx` packages into the renamed SSIS project, add them to the
`.dtproj`, and deploy under the new catalog folder/job name.
