---
name: codex-cleaner
description: Safely inspect and clean Codex, developer, and system temporary files when the user says Codex feels slow, asks to slim down the agent, clean caches, remove temp files, recover disk space, or tidy a Codex workspace without breaking normal use.
metadata:
  short-description: Safely clean Codex and dev caches
---

# Codex Cleaner

Use this skill when the user wants a conservative cleanup for Codex or a developer workstation. The goal is to recover space and reduce obvious clutter while preserving configuration, sessions, plugins, skills, runtimes, project files, and anything that may be needed for normal operation.

## Safety Rules

- Start with inspection unless the user explicitly asks for immediate cleanup.
- Use the bundled script, `scripts/clean_codex.ps1`, only for targets whose contents and age have been checked. Its limitations and the manual workstation workflow are documented below.
- Never delete source code, `.git`, lockfiles, environment files, credentials, installed plugins, installed skills, Codex sessions, Codex state databases, or runtime caches by default.
- Treat `~/.cache/codex-runtimes`, `~/.codex/plugins`, `~/.codex/skills`, `~/.codex/sessions`, and `~/.codex/state_*.sqlite` as keep-by-default.
- Clean only verified regenerable data. A directory named `cache` or `temp` can contain models, runtime environments, backups, or unique output; its name is not sufficient evidence.
- For paths outside the user's profile, verify that the requested cleanup covers that drive or directory. Existing authorization to clean C/D drives or configured temp locations applies; ask only when the scope is still unclear.
- Before deleting, resolve each absolute target and check a separator-bounded approved root. Skip directory junctions, symbolic links, other reparse points, and cloud placeholders; do not traverse a mounted cloud drive or sync folder during a broad disk scan.
- A directory's old timestamp does not prove that its children are old. Check both creation and modification times on individual files, and preserve files used by active tasks. Do not stop applications to force deletion.
- Keep recycle bins unless the user explicitly authorizes permanently emptying them. Keep hibernation/page files, installed drivers, and pending update payloads; disk cleanup does not authorize changing power or virtual-memory settings.
- If a file is locked or in use, skip it and report that it was skipped.

## Workflow

For whole-drive cleanup, redirected temp folders, render leftovers, browser caches, or discrepancies in reclaimed space, read [the workstation cleanup playbook](references/workstation-cleanup.md). It includes the November 2026 C/D-drive case and the checks needed beyond the bundled script.

1. Record actual free bytes on each requested drive, inspect the largest directories, and check `TEMP`, `TMP`, and `[IO.Path]::GetTempPath()` separately. Then preview the bundled targets:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/clean_codex.ps1 -DryRun
```

2. Explain the planned cleanup in plain language. Validate every target from the preview before applying it. The script only accepts paths under the user profile, so it can silently omit a redirected temp folder on D:. It checks only each top-level child's modification time and recursively removes that child; do not apply it when that child contains recent or in-use files, links, or unverified content. Use the playbook's file-level approach for those cases.

3. Clean conservatively:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/clean_codex.ps1 -Apply
```

4. Re-run inspection, recheck original assets and actual free bytes, and summarize the per-drive net change:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/clean_codex.ps1 -DryRun
```

Report successful file deletions separately from actual free-space gains. Do not sum parent/child directory sizes, dry-run estimates, or overlapping cleanup passes as reclaimed disk space. The bundled script's `Removed` value counts only fully removed top-level targets and can omit partial deletions.

## Optional Flags

- `-OlderThanDays 2`: default age threshold for temp files.
- For a conservative general workstation pass, seven days is a useful starting point; verify actual file activity rather than treating any threshold as proof that deletion is safe.
- `-IncludePackageCaches`: include package-manager download caches. Enabled by default when `-Apply` is used through the standard workflow.
- `-IncludeRuntimeCaches`: include large runtime caches. Do not use unless the user explicitly accepts slower future startup or re-downloads.

## Response Style

Keep the summary short and user-facing:

- space reclaimed
- what was cleaned
- what was intentionally preserved
- whether anything was skipped because it was in use

If the user says Codex still feels slow after cleanup, explain that long conversation context can be a bigger cause than disk cache and suggest starting a fresh thread for the next task.
