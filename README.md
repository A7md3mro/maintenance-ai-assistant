# Maintenance AI: ask your maintenance data in English or Arabic

A bilingual **text-to-SQL assistant** for equipment maintenance teams, built with ASP.NET Core MVC (.NET 10). A user types a question such as *"How many preventive maintenance jobs are overdue?"* or *"كم جهاز تحت الضمان؟"*. The app answers with a table, a chart and a short written summary in the same language.

A large language model (Cohere Command A on OCI Generative AI) turns the question into a **read-only SQL query**. The app validates the query, runs it against SQL Server, and then has the model describe the *real* result.

**Evaluation:** 33/33 on an end-to-end benchmark of English and Arabic questions, including multi-turn follow-ups, checked against reference SQL.

## Features

- **Chat over your data.** Answers in English or Arabic (full RTL layout), with follow-up questions, suggestions, charts, Excel/PDF export and saved conversations.
- **Safe SQL by design.** Every AI-generated query passes `SqlGuard` before it runs:
  - one `SELECT`/`WITH` statement only;
  - a keyword blocklist;
  - every `FROM`/`JOIN`/`APPLY` must read one of the three allowed views (no system tables, no other databases).

  `SqlLint` then catches queries that are valid but wrong, such as `TOP` without `ORDER BY` or a year nobody asked for, and lets the model correct itself once.
- **Numbers the model can't get wrong.** Totals, shares, ties and differences are computed in C# (`BuildFacts`), and the model is told to quote them, not calculate them. When a result hits the 5,000-row limit, the real count comes from `COUNT_BIG(*)`.
- **Reports page.** Reviewed, parameterized reports with site, category and date filters. Users can also save their own reports.
- **Insights and alerts.** Executive summary, fault patterns, rule-based alerts, and a weekly report that can be sent by email or a Teams webhook.
- **AI features.**
  - Alert investigation: the model picks checks from a fixed SQL catalogue.
  - Asset risk score: the scoring rules are plain C#, and the AI only writes the summary.
  - Warranty claims: missed claims are found in code, and the AI drafts the claim letter.
- **Answer cache.** Repeated questions skip the model and re-run the saved SQL for fresh data.

## Architecture

```
Browser (chat.js) ──► HomeController.SendMessage
                         ├─ ready-made report title?  → run the report (no AI)
                         ├─ answered before?          → re-run the cached SQL
                         └─ OCIAI.OCI_AI_Query
                              ├─ system prompt + known values + history → LLM (JSON-schema output)
                              ├─ SqlGuard + SqlLint (one self-correction)
                              ├─ run SQL on SQL Server (max 5,000 rows, one retry on error)
                              └─ describe the real result in the user's language
```

### Data model

Three SQL Server views:

| View | One row per | Key columns |
|---|---|---|
| `assets` | asset | `asset_tag`, `asset_name`, `site`, `category`, `manufacturer`, `install_date`, `warranty_end_date` |
| `repair_jobs` | corrective job (failure) | `job_id`, `asset_tag`, `reported_at`, `fault_type`, `status`, `delay_days`, `repair_hours`, `technician` |
| `pm_jobs` | preventive job | `job_id`, `asset_tag`, `scheduled_date`, `pm_type`, `status`, `delay_days`, `technician` |

The full schema is in `App_Data/local-test/create-local-db.sql`.

## Getting started

### Requirements

- .NET 10 SDK
- SQL Server (SQL Express is enough)
- An OCI account with Generative AI access, to use the chat

### 1. Create the sample database

```powershell
powershell -ExecutionPolicy Bypass -File ChatOwnData/App_Data/local-test/setup-local-db.ps1
```

This creates `MaintAILocal` on `localhost\SQLEXPRESS` and fills it with generated sample data: 300 assets, 1,200 repair jobs and 1,500 preventive jobs at five fictional hospitals.

### 2. Configure OCI

1. Copy `ChatOwnData/OCI-example/` to `ChatOwnData/OCI/`.
2. Fill in your user, tenancy and fingerprint, and put your API key `.pem` next to the config.
3. Set your compartment:
   ```powershell
   $env:OCI_COMPARTMENT_ID = "ocid1.compartment.oc1..<your-compartment>"
   ```

`OCI/` and `*.pem` are git-ignored.

### 3. Run

```bash
cd ChatOwnData
dotnet run --launch-profile http
```

Open http://localhost:5176, or http://localhost:5176/?lang=ar for Arabic.

### Connecting real databases

Add one entry per site under `ConnectionStrings` in `appsettings.json`, then open the app with `?app=<key>`. An unknown key returns a clear "site not set up" message and never falls back to another database. Give the app's SQL login read-only rights (`db_datareader`).

### Docker

```bash
cd ChatOwnData
docker compose up -d --build
```

`appsettings.json` and `OCI/` are mounted from `./config/`, never baked into the image. Put `OCI_COMPARTMENT_ID` in a `.env` file.

## Tests

```bash
cd ChatOwnData.Tests
dotnet test
```

- **234 xUnit tests.** They cover:
  - SQL safety: every built-in query passes `SqlGuard`, and 17 attack queries are blocked;
  - reply facts and reply wording;
  - the AI features.

  The AI is replaced by a fake, so no cloud calls are made. Database tests run against `MaintAILocal` and are skipped if it isn't available.
- **End-to-end bot eval.** With the app running:
  ```powershell
  powershell -ExecutionPolicy Bypass -File ChatOwnData/App_Data/local-test/bot-eval/run-bot-eval.ps1 -Label mytest
  ```
  It asks 33 English and Arabic questions, including follow-ups, and compares each answer with a reference SQL. Last result: **33/33**.

## Project layout

```
ChatOwnData/
├── Controllers/        HomeController (chat, reports, alerts), AiFeaturesController
├── Models/             OCIAI (LLM pipeline), SqlGuard, SqlLint, ReportDefinitions,
│                       Insights, Notifications, DashboardVisuals, AiFeatures/
├── Views/              Chat page and Reports page (Razor)
├── wwwroot/            chat.js, reports.js, insights.js, CSS; vendored libraries, no npm
└── App_Data/
    ├── prompts/        the system prompt, hot-reloaded when edited
    └── local-test/     sample database script, bot eval, AI-feature runner
ChatOwnData.Tests/      xUnit tests
```

## Tech stack

- ASP.NET Core MVC (.NET 10), C#
- OCI Generative AI .NET SDK: Cohere Command A, with JSON-schema structured output
- SQL Server via `Microsoft.Data.SqlClient`
- jQuery, Chart.js, DataTables, Bootstrap 5, jsPDF and html2canvas, all vendored
