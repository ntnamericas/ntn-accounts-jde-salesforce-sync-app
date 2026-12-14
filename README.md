# ntn-accounts-jde-salesforce-sync-app

A Mule 4 application that reads changed customer and end-user accounts from the JD Edwards (JDE) Oracle database and writes them to Salesforce `Account` records. The sync is one-way: JDE to Salesforce.

> **Which code this describes:** branch `feature-retryLogic`, commit `042c8c2` (`pom.xml` version `1.1.1-rc36`). Its application files matched `origin/main` as last fetched.

> **Only the `prod` environment is fully configured.** `dev` and `uat` lack the Salesforce OAuth settings the app now requires, so it should fail to start in them. See [Configuration](#configuration).

## Contents

- [How it works](#how-it-works)
- [Triggers and interfaces](#triggers-and-interfaces)
- [Field mapping](#field-mapping)
- [Configuration](#configuration)
- [Build and run](#build-and-run)
- [Known limitations](#known-limitations)
- [Project layout](#project-layout)

## How it works

1. A trigger starts a run: the scheduler, or a call to `POST /accounts`.
2. The app loads a SQL template from `src/main/resources/queryScript/`, chosen by `mule.env` (and by the interface for a manual call), and fills in the parameters.
3. The query runs against Oracle. It selects address book rows (`F0101`) whose search type is `C`, `CX`, `EU`, `EUX` or `N` and whose SIC code is `NBCC`, with data from customer master (`F03012`), addresses (`F0116`) and other JDE tables. The `dev` query is different; see [Known limitations](#known-limitations).
4. `initial-transform.dwl` and then `transformToSFFormat.dwl` map the rows to Salesforce fields.
5. A batch job (`jde-sf-accounts-batch-job`, block size `batch.size`, unlimited failed records) processes one account at a time:
   - If `Address_Type__c` is `C-Customers` or `EU-End User`, the account is **upserted** on the external ID `JDE_AddressNumber__c`. `Address_Type__c` is built from the JDE search type code and its description, so this test depends on the description text in JDE.
   - Otherwise the app looks the account up by `JDE_AddressNumber__c` and **updates** it only if it already exists. It does not create it.
6. A batch aggregator groups results in hundreds and may email a JSON attachment of them (see [Known limitations](#known-limitations) for when it does).

Address numbers are offset: Salesforce values such as `JDE_AddressNumber__c`, `AccountNumber`, `Bill_To_Number__c` and `Parent_Number__c` are the JDE number **plus 90000000**.

### The watermark

The app keeps the start time of the last run in a Mule object store (key `previousJobRun`, entry TTL 3 days). The scheduled query picks up rows changed since then.

- The value is a JDE Julian date (`CYYDDD`) and a time (`HHmmss`), both taken in `America/New_York`.
- With no stored value (first run, or the entry has expired), the watermark is "now", so earlier changes are **not** loaded. Use the [manual trigger](#manual-run-post-accounts) to backfill.
- It is saved after the query and transforms succeed and the batch job has been started. The batch runs asynchronously, so records that fail in Salesforce do not hold the watermark back and are not retried automatically.

## Triggers and interfaces

### Scheduler (`jde-to-sf-flow`)

Runs every `scheduler.frequency` **minutes** (30 in `common.yaml`), starting after `scheduler.startDelay` (0). Concurrent scheduled executions are disallowed.

### Manual run: `POST /accounts`

Defined in `retry.xml`. It listens on plain HTTP at `0.0.0.0:8081`; both are hard-coded, so the `http.host` and `http.port` properties do not affect it. There is **no authentication**, and no HTTP method restriction is configured.

The JSON body selects what to run with `interface` (case-insensitive):

| `interface` | Extra input | Selects |
|---|---|---|
| `ACCOUNTS` | body `date`, `time` | Accounts changed since the given JDE Julian date and time |
| `JDENUMBER` | header `jdenum` | The listed JDE address numbers (`ABAN8`, **without** the 90000000 offset) |
| `REPCODE` | header `repcode` | Accounts with the listed rep codes (`ABAC04`) |

The header values are placed verbatim inside a SQL `IN (...)` clause, so they must be SQL literals separated by commas (quote the rep codes).

```powershell
Invoke-WebRequest -Method Post -Uri http://localhost:8081/accounts -ContentType application/json -Body '{"interface":"ACCOUNTS","date":"126348","time":"000000"}'
```

```powershell
Invoke-WebRequest -Method Post -Uri http://localhost:8081/accounts -ContentType application/json -Headers @{jdenum='32155,32156'} -Body '{"interface":"JDENUMBER"}'
```

```powershell
Invoke-WebRequest -Method Post -Uri http://localhost:8081/accounts -ContentType application/json -Headers @{repcode="'123'"} -Body '{"interface":"REPCODE"}'
```

(`126348` is 14 December 2026.)

- Success returns `204` with reason phrase `RETRY INITIATED SUCCESSFULLY`. It does not report Salesforce results.
- An unknown `interface` is only logged, and still returns `204`.
- **All three options overwrite the scheduler's watermark with the current time.** After a `JDENUMBER` or `REPCODE` run, or an `ACCOUNTS` run with a recent `date`, changes made since the last scheduled run can be skipped.

### Outbound connections

| System | Use | Details |
|---|---|---|
| Oracle (JDE) | Read only (`db:select`) | `ojdbc11`, service name connection |
| Salesforce | `upsert`, `query`, `update` on Account | OAuth 2.0 client credentials |
| Microsoft Graph | Error and result email | Outlook 365 connector, OAuth 2.0 client credentials |

The SMTP configuration is still declared in `global.xml`, but both `email:send` steps are commented out.

### Errors and notifications

`global-error-handler` (`on-error-propagate`) emails the app name, error type and description to `smtp.to`, sent from the mailbox `outlook.user`. It is referenced both by the flows and by inner `try` scopes, so one failure, such as a database error, can send more than one email.

`log4j2.xml` writes to `${mule.home}/logs/mule-application.log` (10 MB rotation, 10 files).

## Field mapping

The full mapping is in [`initial-transform.dwl`](src/main/resources/dwl/initial-transform.dwl) (JDE columns to fields) and [`transformToSFFormat.dwl`](src/main/resources/dwl/transformToSFFormat.dwl) (what is actually sent).

- Many coded values are sent as `code-description`, with descriptions looked up in the JDE user defined codes (`F0005`).
- Missing values are generally sent as empty strings rather than omitted, so a blank in JDE can clear a value in Salesforce.
- `OwnerId`, `Account_Coordinator__c`, `Account_Engineer__c`, `Account_Marketing_Rep__c` and `Bill_To_Account__c` come from IDs stored in JDE tables `F57DOLCU` and `F4780`.
- Search types `C` and `CX` get the customer record type, `EU` and `EUX` the end-user record type (IDs hard-coded in the transform). `CX` and `EUX` are marked inactive. `N` gets an empty record type.
- **Not sent**, although queried or computed: parent account reference (`Parent`), effective date, date account opened, date of last credit review and Dun & Bradstreet rating. `Year_Started__c` is always empty because the two transforms use different names for it (`YearStarted` and `Year_Started__c`).

## Configuration

### Required runtime properties

| Property | Purpose |
|---|---|
| `mule.env` | Picks the property files and SQL templates. No default. |
| `encrypt.key` | Blowfish key for the secure property files. It is not in the repository and has no default. |

`mule-artifact.json` has an empty `secureProperties` list, so `encrypt.key` is not marked for masking. Add it there if the deployment target should hide it.

| `mule.env` | Starts? | Scheduled query | Manual `JDENUMBER` / `REPCODE` | JDE data schema |
|---|---|---|---|---|
| `prod` | configured | `sqlScript-prod.dwl` | yes | `PRODDTA` |
| `uat` | no: Salesforce OAuth settings missing | `sqlScript-uat.dwl` | yes | `CRPDTA` |
| `dev` | no: Salesforce OAuth settings missing | `sqlScript-dev.dwl` (broken) | no template | `CRPDTA` (codes from `TESTCTL`) |
| `local` | no: no database, Salesforce or email settings | no template | no template | n/a |

To enable `dev` or `uat`, add `sf.tokenEndpoint` to the environment's properties file, and `sf.oauth.consumerKey` and `sf.oauth.consumerSecret` (encrypted) to its secure file.

The `pd` and `py` SQL templates have no matching property files.

### Shared settings (`properties/common.yaml`)

| Key | Value | Purpose |
|---|---|---|
| `scheduler.frequency` / `scheduler.startDelay` | `30` / `0` | Scheduler timing, in minutes |
| `batch.size` | `1000` | Batch block size (the email aggregator size, 100, is hard-coded) |
| `reconnect.attempts` / `reconnect.frequency` | `5` / `120000` ms | Database connection retries; deployment fails if they are exhausted |
| `salesforce.object` / `salesforce.externalId` | `Account` / `JDE_AddressNumber__c` | Upsert target and key |
| `log.category` | `TRACKING` | Category for the "no data" log lines |

Many other keys in that file (`api.*`, `mock.*`, `http.retry*`, `healthPath`, `json.logger.*` and so on) are not referenced by the flows. There is no health endpoint.

### Per-environment settings

In `<env>-properties.yaml`:

| Area | Keys |
|---|---|
| Database | `db.host`, `db.port`, `db.svc` |
| Salesforce | `sf.tokenEndpoint` |
| Outlook | `outlook.BaseURL`, `outlook.tokenURL`, `outlook.scopes`, `outlook.user` |
| Outlook token store | `objectstore.maxEntry`, `objectstore.ttl`, `objectstore.expInterval` |
| Email | `smtp.to` (comma-separated recipients), `app.env` (shown in the error subject) |
| SMTP (unused, but still referenced) | `smtp.host`, `smtp.port` |

Encrypted, in `<env>-secure-properties.yaml`:

| Area | Keys |
|---|---|
| Database | `db.user`, `db.password` |
| Salesforce | `sf.oauth.consumerKey`, `sf.oauth.consumerSecret` |
| Outlook | `outlook.client_id`, `outlook.client_secret` |
| SMTP (unused, but still referenced) | `smtp.user`, `smtp.password` |

The older `salesforce.userName`, `consumerKey`, `password`, `securityToken` and `tokenUrl` entries are no longer read. Neither is `local-secure-properties.yaml`'s unencrypted `client-id` / `client-secret`.

## Build and run

### Prerequisites

- JDK 17
- Maven, with access to the MuleSoft repositories in `pom.xml`
- Mule Enterprise runtime (the app uses EE components such as Transform Message and Batch). `pom.xml` targets 4.9.1; `mule-artifact.json` sets a minimum of 4.9.0
- Network access to the JDE database, Salesforce and Microsoft Graph

### Build

```powershell
mvn clean package
```

The deployable JAR is written to `target/`.

### Run

In Anypoint Studio, import the project and add these VM arguments to the run configuration:

```text
-M-Dmule.env=<env> -M-Dencrypt.key=<key>
```

On a standalone runtime, copy the JAR into `$MULE_HOME/apps` and pass the same two properties when starting Mule.

> **Warning:** the scheduler starts as soon as the app is deployed. As configured today the only complete environment is `prod`, so a local run with `mule.env=prod` reads production JDE data, writes to Salesforce and sends email. To test safely, complete the `uat` settings first.

`pom.xml` has no deployment configuration, and the project has no MUnit tests. The build and run steps above were not executed while writing this README.

## Known limitations

These come from reading the code; none were reproduced against live systems.

### Data can be missed or go unreported

- **Change detection compares date and time separately** (`date >= X AND time >= Y`). A row changed on a later day but at an earlier time of day than the watermark does not match. The clearest case is a run shortly after midnight following one shortly before it.
- **The watermark assumes JDE timestamps are in US Eastern time.** Check this against the JDE server.
- **Manual runs move the watermark**, as described above.
- **Failed records are not retried.** Recover them with a manual `JDENUMBER` run.
- **Results of the update path are lost.** The update response is reshaped twice, leaving nothing for the report, so neither successes nor failures of those updates are emailed.
- **The result email depends on the first record of each group of 100.** It is sent even when everything succeeded (with the subject `Error Payload for Accounts`), and is skipped, failures included, when the first record has no result (such as an account that took the update path).
- **Accounts with no address row in `F0116` are excluded**, despite the left join.
- `F03012` changes made by JDE program `B03B0131` are ignored in `uat` and `prod`; `prod` also ignores `B0100024`.
- The watermark entry expires after 3 days, so an outage longer than that loses the backlog.

### The `dev` query

- It returns different column names from those `initial-transform.dwl` reads (for example it has no `SHIPTONUM`), so it cannot produce valid records.
- It compares against the current date instead of the watermark date.
- There are no `dev` templates for `JDENUMBER` or `REPCODE`.

### Security

- **SQL injection:** `jdenum`, `repcode`, `date` and `time` from the request are concatenated into SQL.
- The `/accounts` endpoint is unauthenticated, unencrypted and listens on all interfaces. Restrict it at the network level.
- Account payloads, including credit data, are written to the log at `INFO` level and attached to email.
- Encrypted credentials are committed to the repository; their protection depends on keeping `encrypt.key` out of it.

### Other

- Salesforce upsert is set to `reconnect-forever`, so a lasting connectivity problem stalls the batch.
- The committed `mule-artifact.json` looks like a generated build descriptor: it names version `1.1.1-rc34` while `pom.xml` says `rc36`.
- `pom.xml` configures no resource filtering, so check that the `${project.artifactId}` app name in `common.yaml` shows correctly in error email subjects.
- `finalMappingPayload.dwl`, `unsuccessfulLogging.dwl`, `emailErrorHandling.dwl` and `JDE.json` are not referenced by any flow.

## Project layout

```
src/main/mule/
  jde-salesforce-flow.xml   Scheduler flow and the shared query/batch flow
  retry.xml                 POST /accounts manual trigger
  global.xml                Database, Salesforce, email, object stores, properties
  global-error-handler.xml  Error email
src/main/resources/
  queryScript/              SQL templates per environment and interface
  dwl/                      DataWeave transforms
  properties/               common.yaml and per-environment files
```
