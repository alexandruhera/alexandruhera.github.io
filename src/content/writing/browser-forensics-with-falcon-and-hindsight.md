---
title: "Browser forensics with Falcon Fusion and Hindsight"
date: 2026-11-28
description: "How the Falcon workflow selects Windows browser profiles, names Hindsight reports, and decides when a ZIP is ready to retrieve."
---

Suppose a Falcon alert points to a suspected download on a Windows endpoint. You have the sensor ID and an approximate time. What did the browser record around that time? Hindsight can parse visits and download records from a browser profile and place them on a timeline. That gives the analyst a place to look for the URL and the surrounding activity. Whether the downloaded file subsequently ran is a separate question for the endpoint telemetry. [Hindsight project](https://github.com/RyanDFIR/hindsight)

I built this workflow to put that timeline within reach of an analyst working in Falcon. The analyst chooses an endpoint, a browser and a report format. Falcon Fusion SOAR coordinates the steps. Real Time Response (RTR) stages the executable, runs the endpoint scripts and retrieves the archive. Hindsight does the forensic parsing. The original project includes screenshots of the collection loop and the completed **Get file** action. The script revisions linked below explain how the original collection worked and what changed later. [Original workflow and screenshots](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/7bf009c8c8315ef11955cef7852fc77e60ca9d28/README.md)

## Which steps belong in Fusion?

Start with the actions available in the workflow builder. In this workflow, device lookup supplies the hostname and platform, a condition gates the Windows path, RTR **Put file** stages the executable, and **Get file** retrieves the finished archive. Fusion also owns the loop that decides when to call the collector again. Slack notification is a separately configured integration. These steps can be assembled in the workflow itself. [Workflow configuration](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/README.md#configure-fusion) · [CrowdStrike’s Fusion SOAR overview](https://developer.crowdstrike.com/blog/get-started-with-falcon-fusion-soar/)

The choice depends on the flexibility you need and how mature the available Falcon SOAR action is for that task. For example, a native condition can read a status field and choose a branch. Deciding *what that status means on disk* is where this implementation uses PowerShell: it can inspect each browser profile, invoke a local executable with profile-specific arguments, and compare the contents of a ZIP with its source files. If a native action in your tenant exposes the inputs, result fields and failure outcomes you need, that step is a candidate for the builder. The scripts show one implementation; the repository documents the bindings to configure in Falcon. [Collector implementation](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-collection.ps1) · [Workflow bindings](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/docs/workflow.md)

## What the operator configures

The trigger requires a sensor ID, a browser and an output format. It offers Google Chrome, Microsoft Edge and Brave, with XLSX, JSONL or SQLite output. Chrome and XLSX are the defaults. Here is an example with a fictional sensor ID. [Trigger schema](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/trigger-input.json)

```json
{
  "deviceID": "0123456789abcdef0123456789abcdef",
  "selected_browser": "Google Chrome",
  "output_format": "xlsx"
}
```

The sensor ID tells Falcon where to run the RTR actions. The endpoint scripts need different inputs. For example, the trigger has no working-directory field. An upstream workflow step chooses that directory, passes it to Prepare, and uses the returned path when staging the executable. [Trigger schema](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/trigger-input.json) · [Prepare input schema](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-preparation-input.json) · [Operator field mappings](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/README.md#configure-fusion)

## How values get into PowerShell and back to Fusion

Each script has an input schema and an output schema in the repository. When configuring the action, register those schemas and map upstream values into the input fields. The schemas describe the shape of the data. The live value reaches PowerShell as a string parameter named `json_input`. Consider this illustrative input for Prepare. [Action registration and mappings](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/README.md#configure-fusion)

```json
{"forensic_analysis_path":"C:\\Falcon\\Hindsight\\case-042"}
```

The doubled backslashes are JSON escaping. These lines from Prepare turn the string into a PowerShell object and read its path property. [Preparation script](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-preparation.ps1)

```powershell
$request = $json_input | ConvertFrom-Json
$path = $request.forensic_analysis_path
```

The original Prepare script removed an existing working directory recursively and recreated it. The revised script creates the supplied directory if necessary and rejects it if it already contains files. On success, the revised script places the resolved path and a Boolean flag in a result object, then emits it with `$result | ConvertTo-Json -Depth 3`. For the example above, a successful response has this shape. [Original Prepare](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/7bf009c8c8315ef11955cef7852fc77e60ca9d28/001-hindsight-preparation.ps1) · [Revised Prepare](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-preparation.ps1) · [Output schema](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-preparation-output.json)

```json
{"has_processing_errors":false,"forensic_analysis_path":"C:\\Falcon\\Hindsight\\case-042"}
```

That response is action output. Neither version of Prepare writes a JSON file for Fusion to collect. On failure it returns `has_processing_errors` and `exception_messages`, which is why the output schema does not require the path on every branch. On success, RTR **Put file** stages `hindsight.exe` in the prepared directory. Process receives both the directory and the full executable path. [Preparation output schema](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-preparation-output.json) · [Processing input schema](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-processing-input.json)

| Value | Where it comes from | Where it goes |
|---|---|---|
| `selected_browser`, `output_format` | Analyst’s trigger selections | Process chooses the browser directory and report format. |
| `system_hostname` | Device details | Process includes it in each report name. |
| `forensic_results` | Process returns an array of expected report paths | Map the array into Collect, preserving individual paths even for one profile. |
| `run_id` | Revised Process generates it once per launch | Revised Collect uses the same ID on each poll. |
| `zip_file_path` | Collect returns the archive path on success | RTR **Get file** uses that endpoint path to transfer the ZIP. |

The revised collection input schema also requires `forensic_analysis_path`, `system_hostname`, `analysis_timestamp` and `selected_browser`. The original collector used the hostname, browser and timestamp to name its archive. The revised collector still accepts those fields under its schema and uses the run ID for the ZIP name. [Original collector](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/7bf009c8c8315ef11955cef7852fc77e60ca9d28/001-hindsight-collection.ps1) · [Revised collection input schema](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-collection-input.json) · [Revised collector](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-collection.ps1)

## How profile discovery works

RTR runs separately from the interactive user's session. In the original script, Process stripped the domain prefix and matched the username against the end of a local profile path. In the revised script, Process reads the domain and username from Windows, resolves that account's security identifier (SID), and uses the SID to find its local profile. Under the selected browser's user-data directory, it looks for immediate child directories named `Default` or names such as `Profile 1`. [Profile discovery](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-processing.ps1#L94-L123)

The revised trigger also accepts an optional lookback. If an analyst supplies `profile_history_days: 7`, Process checks when each profile's Chromium `History` file was last written. A file written exactly seven days before processing qualifies. So does one written yesterday, even if it contains visits from months ago. Omitting the field selects all matching profile directories. Process returns `no_match` when none qualify. Otherwise it starts a background worker for each selected profile and returns the expected report paths to Fusion. [Selection and launch logic](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-processing.ps1#L82-L176)

For each qualifying profile the worker passes Hindsight four arguments: `-i` points to the browser profile, `-o` supplies the output base path, `-f` selects XLSX, JSONL or SQLite, and `-t UTC` sets the report timezone. For an analyst reading a workbook, XLSX is a convenient choice. For a query across timeline rows, SQLite is useful. The JSONL option produces a forensic report with one JSON record per line. [Hindsight invocation](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-processing.ps1#L10-L24) · [Report-format checks](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/tests/hindsight_fixture.py)

## How the filenames are built

The original Process script formatted UTC time as `yyyy-MM-ddTHH-mm`. For a fictional Chrome run on `WIN-DFIR-042` at 14:32 UTC, the report for `Profile 1` and the ZIP containing it would have these names. The report includes the profile name because each profile gets its own output. The ZIP groups the reports for the run. [Original report naming](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/7bf009c8c8315ef11955cef7852fc77e60ca9d28/001-hindsight-processing.ps1) · [Original ZIP naming](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/7bf009c8c8315ef11955cef7852fc77e60ca9d28/001-hindsight-collection.ps1#L30-L37)

```text
WIN-DFIR-042-Google-Chrome-Profile-1-2026-11-28T14-32.xlsx
WIN-DFIR-042-Google-Chrome-2026-11-28T14-32.zip
```

The current Process script keeps the same minute precision and generates a 32-character run ID. Two runs started in the same minute can therefore produce distinct filenames. The collector names the archive `hindsight-<run_id>.zip`. Using one fictional run ID, the corresponding pair looks like this. [Current report naming](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-processing.ps1#L124-L156) · [Current ZIP naming](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-collection.ps1#L76-L85)

```text
WIN-DFIR-042-Google-Chrome-Profile-1-2026-11-28T14-32-53a001e2e16c46e99a7cbb0cb708ab32.xlsx
hindsight-53a001e2e16c46e99a7cbb0cb708ab32.zip
```

## How Fusion knows the archive is ready

**In the original workflow**, Process returned its list of expected filenames through its JSON output. Collect called `Test-Path` for each one and passed the files to `Compress-Archive`. Those scripts contain no instruction to write a JSON manifest or a per-report status file into the Hindsight directory. A report appearing on disk was enough for that existence check, even if its writer still had work to do. The documented workflow polled up to 15 times within 15 minutes; the workflow owned that budget. [Original Process](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/7bf009c8c8315ef11955cef7852fc77e60ca9d28/001-hindsight-processing.ps1) · [Original Collect](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/7bf009c8c8315ef11955cef7852fc77e60ca9d28/001-hindsight-collection.ps1) · [Original workflow](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/7bf009c8c8315ef11955cef7852fc77e60ca9d28/README.md)

**In the revised repository scripts**, the worker captures Hindsight's exit code and checks the output for the selected format. It then writes a status file beside the report by appending `.status.json` to the full report filename. That file records the run ID and the outcome for one profile. Fusion passes the list of expected reports to Collect in `forensic_results`. The ZIP contains the reports themselves. [Worker and status file](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-processing.ps1#L10-L65) · [Archive contents](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-collection.ps1#L76-L90)

Each call to Collect makes one attempt. A missing status file means collection is pending and Fusion can poll again. A worker failure or a marker from a different run makes collection fail. Once all reports are ready, Collect opens the ZIP and compares the SHA-256 hash of each decompressed entry with its source report. Only after those checks pass does it return `ready` and `zip_file_path` for the retrieval step. [Collection checks and return values](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-collection.ps1#L39-L135)

There are two distinct decisions for the workflow author. After Process, `started` enters the collection loop, `no_match` tells the analyst that no profiles qualified, and `failed` goes to error handling. Inside the loop, branch on `collection_status`: both a pending result and a failed result carry `has_processing_errors: true`, but only the pending result calls for another poll. If the time or attempt budget runs out, the documented recovery path retains the run directory. Retrieval and cleanup are separate workflow steps. [Process output schema](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-processing-output.json) · [Collection output schema](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-collection-output.json) · [Polling and retrieval](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/docs/workflow.md#polling-and-retrieval)

## What the analyst can check in the report

Return to the suspected download. Open the retrieved ZIP, choose the report for the relevant browser profile, and examine the timeline around the alert time. Look for the URL visit and any download record the profile contains. Preserve the distinction in the case notes: seeing a visit, seeing a download record and seeing an endpoint process start are three separate observations.

The repository includes a reproducible example of the first observation. Its fixture creates a synthetic Chromium History database with a visit to `https://example.invalid/falcon-hindsight-test`. For XLSX, the verifier opens the archived workbook and looks for that URL in the **Timeline** sheet. For SQLite it queries the `timeline` table, and for JSONL it checks each record’s `url` field. That gives the reader a concrete acceptance check for the parser and the archive. It exercises one synthetic visit; the opening download scenario is an illustration, not a finding from that test. [Synthetic fixture and verification](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/tests/hindsight_fixture.py) · [PowerShell smoke test](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/tests/HindsightSmoke.Tests.ps1)
