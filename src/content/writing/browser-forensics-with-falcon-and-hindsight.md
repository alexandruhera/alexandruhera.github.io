---
title: "Browser forensics with Falcon Fusion and Hindsight"
date: 2026-11-28
description: "How the Falcon workflow selects Windows browser profiles, names Hindsight reports, and decides when a ZIP is ready to retrieve."
---

I built this workflow so an analyst could select a Windows endpoint and a browser in Falcon Fusion, then retrieve the Hindsight reports through Real Time Response (RTR). A report can appear on disk while Hindsight is still writing it. The original collector looked for the expected files. The current scripts give Fusion a way to tell when each worker has finished. [Original collector](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/7bf009c8c8315ef11955cef7852fc77e60ca9d28/001-hindsight-collection.ps1) · [Current collector](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-collection.ps1)

## What the operator configures

The trigger requires a sensor ID, a browser and an output format. It offers Google Chrome, Microsoft Edge and Brave, with XLSX, JSONL or SQLite output. Chrome and XLSX are the defaults. Here is an example with a fictional sensor ID. [Trigger schema](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/trigger-input.json)

```json
{
  "deviceID": "0123456789abcdef0123456789abcdef",
  "selected_browser": "Google Chrome",
  "output_format": "xlsx"
}
```

Fusion supplies an absolute working directory. Prepare creates it if needed and rejects a directory that already contains files. Process expects the staged `hindsight.exe` in that directory. [Prepare script](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-preparation.ps1) · [Process script](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-processing.ps1#L138-L145)

## How profile discovery works

RTR runs separately from the interactive user's session. Process reads the domain and username from Windows, resolves that account's security identifier (SID), and uses the SID to find its local profile. Under the selected browser's user-data directory, it looks for immediate child directories named `Default` or names such as `Profile 1`. [Profile discovery](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-processing.ps1#L94-L123)

If an analyst supplies `profile_history_days: 7`, Process checks when each profile's Chromium `History` file was last written. A file written exactly seven days before processing qualifies. So does one written yesterday, even if it contains visits from months ago. Omitting the field selects all matching profile directories. Process returns `no_match` when none qualify. Otherwise it starts a background worker for each selected profile and returns the expected report paths to Fusion. [Selection and launch logic](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-processing.ps1#L82-L176)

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

The current worker captures Hindsight's exit code and checks the output for the selected format. It then writes a status file beside the report by appending `.status.json` to the full report filename. That file records the run ID and the outcome for one profile. Fusion passes the list of expected reports to Collect in `forensic_results`. The ZIP contains the reports themselves. [Worker and status file](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-processing.ps1#L10-L65) · [Archive contents](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-collection.ps1#L76-L90)

Each call to Collect makes one attempt. A missing status file means collection is pending and Fusion can poll again. A worker failure or a marker from a different run makes collection fail. Once all reports are ready, Collect opens the ZIP and compares the SHA-256 hash of each decompressed entry with its source report. Only after those checks pass does it return `ready` and `zip_file_path` for the retrieval step. [Collection checks and return values](https://github.com/alexandruhera/crowdstrike-hindsight-soar/blob/e3530aede2f4f3a5f8d7e31ce73d63097801e4d5/001-hindsight-collection.ps1#L39-L135)
