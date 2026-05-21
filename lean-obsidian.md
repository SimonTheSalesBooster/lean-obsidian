# Lean Obsidian — Vault Audit + Restore

Audit the Obsidian vault for rogue folders and restore the canonical lean structure.

## What This Does

1. Reads the canonical 4-folder structure from the rule file
2. Lists every top-level folder in the vault
3. Flags any folder that isn't in the canonical list
4. For each rogue folder: moves its files to the correct home, then removes the empty folder
5. Reports what was found and what was fixed

## Canonical Structure

```
01 Now           → active work today
02 Sales Show    → unpublished content (publish → move to 04)
03 Investing Show → unpublished content (publish → move to 04)
04 Timeless      → everything published, done, or reference
Daily Notes      → Obsidian auto-creates (plugin)
Excalidraw       → Obsidian auto-creates (plugin)
```

## Execution

### Step 1: Set variables

```bash
VAULT="/Users/Simon/Library/CloudStorage/GoogleDrive-severino@strategysprints.com/Shared drives/Team Sprints/TEAM Strategy Sprints/1 Operations/Obsidian Vault/SimVault26"

ALLOWED=("01 Now" "02 Sales Show" "03 Investing Show" "04 Timeless" "Daily Notes" "Excalidraw")
```

### Step 2: Audit — find rogue folders

```bash
ls "$VAULT" | grep -v "^\." | while read folder; do
  match=false
  for allowed in "${ALLOWED[@]}"; do
    [ "$folder" = "$allowed" ] && match=true && break
  done
  [ "$match" = false ] && echo "ROGUE: $folder"
done
```

For each rogue folder found:
- Check how many files it contains
- Decide the correct destination (see routing table below)
- Report to the user before moving anything

### Step 3: Route files to correct homes

**Routing table:**

| Rogue folder type | Move files to |
|---|---|
| Agent logs, reports, registry | `04 Timeless/` |
| Board meeting files | `04 Timeless/Board/` (create Board subfolder if needed — this is the one allowed exception) |
| Active project work | `01 Now/` |
| Content drafts | `02 Sales Show/` or `03 Investing Show/` based on content |
| Archive / historical | `04 Timeless/` |
| People notes | `04 Timeless/` |
| Anything else | `04 Timeless/` — when in doubt, land here |

### Step 4: Remove empty rogue folders

After moving files, `rmdir` each rogue folder. If not empty after attempted moves (e.g., has nested subfolders), report to user — do not force-delete.

### Step 5: Report

Post a clean summary:

```
## Lean Obsidian Audit — YYYY-MM-DD

**Vault:** [path]

**Status:** ✅ Clean / ⚠️ Repaired

**Rogue folders found:** N
**Files moved:** N
**Folders removed:** N

**Moves made:**
- [folder] → [destination] (N files)

**Current structure:**
01 Now          [N files]
02 Sales Show   [N files]
03 Investing Show [N files]
04 Timeless     [N files]
Daily Notes     [N files]
```

## Adapting for Your Vault

If your channel folders have different names, update the `ALLOWED` list and routing table at the top of this skill. The logic is the same regardless of what you call folders 02 and 03.

## Notes

- **Never delete files** — only move them. If a file has nowhere obvious to go, land it in `04 Timeless/`.
- **Board subfolder** is the one allowed sub-structure inside `04 Timeless/`. Agent task queues (`Board/{Advisor} Tasks/queue/active/done/failed/`) live here.
- **Quarterly Reviews** subfolder inside `04 Timeless/` is also preserved — Simon reviews these regularly.
- Run this skill after any session where agents have been creating files in new locations.
