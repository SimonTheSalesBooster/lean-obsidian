# Strategy Sprints' production deployment

This is the canonical vault structure Strategy Sprints runs internally. The `/lean-obsidian` skill is used to audit and restore the structure whenever agents add rogue folders.

## How we use it

15 AI advisors write to Obsidian daily — agent logs, board meetings, task queues, research briefs, quarterly reviews. Without a hard constraint, every agent eventually creates a folder it thinks makes sense. Within weeks: vault sprawl.

The fix is two-part:

1. **Hard rule in `workflow.md`** (loaded into every Claude session globally): no new folders, ever. Default to `04 Timeless/`.
2. **`/lean-obsidian` skill**: run when drift is detected. Audits the vault, moves files, removes rogue folders, reports what changed.

## Our vault paths

```
VAULT="/Users/Simon/Library/CloudStorage/GoogleDrive-severino@strategysprints.com/Shared drives/Team Sprints/TEAM Strategy Sprints/1 Operations/Obsidian Vault/SimVault26"

Canonical folders:
  01 Now
  02 Sales Show
  03 Investing Show
  04 Timeless
  Daily Notes      (plugin auto)
  Excalidraw       (plugin auto)
```

## The global rule we add to workflow.md

```markdown
### Obsidian Vault — NO NEW FOLDERS (HARD RULE)

4 folders only: 01 Now, 02 Sales Show, 03 Investing Show, 04 Timeless.

| Folder | Use |
|---|---|
| `01 Now` | Active/current: session agendas, today's drafts, immediate deliverables |
| `02 Sales Show` | Articles/content to publish. After publishing → move to `04 Timeless`. |
| `03 Investing Show` | Articles/content to publish. After publishing → move to `04 Timeless`. |
| `04 Timeless` | Published + reference + agent queues (Board/) + archive. |
| `Daily Notes` | Obsidian auto-creates. Do not touch. |

Publishing workflow: file in 02 or 03 = still needs publishing. After published → move to 04 Timeless.

Before writing any file to Obsidian: confirm target folder exists. If unsure → 04 Timeless. NEVER create a new folder.
```

## What S2 (Boris Ops agent) checks daily

S2's health check includes a vault drift detector:

```bash
ALLOWED="01 Now|02 Sales Show|03 Investing Show|04 Timeless|Daily Notes|Excalidraw|\\.|\[Template\]"
ROGUE=$(ls "$VAULT" | grep -vE "$ALLOWED")
if [ -n "$ROGUE" ]; then
  echo "VAULT DRIFT: unexpected folder(s): $ROGUE"
  # post RED alert to #alerts
fi
```

If any unexpected folder appears, S2 posts a RED alert and files a repair task before the next agent run.

## Why this matters

The most common failure mode we've seen: an agent creates `08 Agents/` to store its logs. Another creates `09 Board/`. Three months later, 9 top-level folders, nobody knows which is canonical, agents start writing to stale paths. We rebuilt from scratch twice before adding the hard rule.

The insight: agents aren't malicious — they're just optimizing locally. The constraint has to be global, loaded on every session, not just remembered once.

---

For the full audit skill, see [`lean-obsidian.md`](lean-obsidian.md).
