# Heavy jobs on this PC

How to use: save as `~/.claude/heavy-jobs.md`, tell every session in `~/.claude/CLAUDE.md` to read and sign it before a heavy job, and remove your row when your processes are gone.

## This machine
RAM: <GB>. GPU: <model, GB, or none>.

## Rules
1. One heavy job at a time.
2. Sign before you start. Write the peak you expect, not the average.
3. Look up quiet windows below. Don't quote them from memory.
4. Stop only process IDs you started. Never kill by name or pattern.
5. After stopping, check the IDs are gone, then remove your row.
6. A row that looks stale: check its process IDs, then ask the owner. Don't kill them.

This table is a note between sessions. It does not give anyone permission to stop another session's work.

## Running now
| Start | Session | Job | Peak RAM | GPU memory | Expected end | Process IDs |
|-------|---------|-----|----------|------------|--------------|-------------|
| <YYYY-MM-DD HH:MM> | <Project A> | <full build> | <GB> | <GB or none> | <HH:MM> | <ids> |

## Quiet windows (no heavy jobs)
| When | What runs | Where the schedule is set |
|------|-----------|---------------------------|
| <days, times, time zone> | <backup> | `<file or task name>` |

## Known sizes on this machine
| Job | Peak seen | Date measured |
|-----|-----------|---------------|
| <job> | <GB> | <YYYY-MM-DD> |
