---
name: shared-pc-heavy-jobs
description: "Rules for heavy work when several Claude Code sessions share one computer: check memory, sign a shared table, run one heavy job at a time, stop only your own processes and confirm they are gone. Use when about to run a build, dev server, test suite, render, GPU job, model load, big download or container, when a background task was killed, when memory is low, or before stopping any process."
---

# Heavy jobs on a shared PC

Sessions cannot see each other's plans. Two large jobs can start at once and run the machine out of memory. On our PC (32 GB RAM, one 16 GB GPU, about a dozen project sessions), overlapping heavy jobs led Claude Code's low-memory protection to stop background jobs several times. Website dev servers and builds measured 10-11 GB three times.

## Before you start

1. Decide if it is heavy. Our suggestion: more than a few GB of RAM, any real GPU use, or anything you have seen get large.
2. Read the shared table (we'd keep it at `~/.claude/heavy-jobs.md`). If it is missing, make it with these columns:

```
| Start | Session | Job | Peak RAM | GPU memory | Expected end | Process IDs |
```

3. **One heavy job at a time.** If a row is active, wait or ask the owner.
4. Check quiet windows (backups and other scheduled work) by reading where they are written. Do not quote them from memory. A session here once gave helpers a time that was wrong.
5. Check free memory.
6. Add your row. Write the **peak** you expect, not the average, because the peak is what knocks other jobs over.

### Free memory

Windows (PowerShell):

```powershell
$o = Get-CimInstance Win32_OperatingSystem
"{0:N1} GB free of {1:N1} GB" -f ($o.FreePhysicalMemory/1MB), ($o.TotalVisibleMemorySize/1MB)
```

Linux (read the `available` column): `free -h`

macOS (prints a free percentage near the end): `memory_pressure`

NVIDIA GPU, any system: `nvidia-smi --query-gpu=memory.used,memory.total --format=csv`

## While it runs

Write down the process ID of everything you start, at the moment you start it.

- PowerShell: `$p = Start-Process <program> -ArgumentList '<args>' -PassThru; $p.Id`
- macOS/Linux: `<command> & echo $!`
- Git Bash on Windows: `$!` is not the Windows process ID. Run `ps` and read the `WINPID` column.

Jobs often start child processes. List them while the parent is still running:

- PowerShell: `Get-CimInstance Win32_Process -Filter "ParentProcessId=<pid>" | Select-Object ProcessId, Name, CommandLine`
- macOS/Linux: `pgrep -P <pid>`

Children can have children. Repeat for each ID you find.

## Stopping

**Stop only process IDs you started.** Never kill by name or by a command-line pattern. We once did, and the process belonged to another session.

- PowerShell: `Stop-Process -Id <pid>,<child-pid>`
- macOS/Linux: `kill <pid> <child-pid>`

Stopping a background task is not proof that its processes ended. Once, it left up to 3 copies of a GPU job plus about 190 log-watch processes running for hours.

## Confirm they are gone

PowerShell (no output means gone):

```powershell
Get-Process -Id <pid>,<child-pid> -ErrorAction SilentlyContinue
```

macOS/Linux (only the header line means gone):

```bash
ps -p <pid>,<child-pid> -o pid,ppid,etime,command
```

IDs get reused. If one is still listed, check the program name and start time before acting. Then clear your row in the table.

## If your job was stopped for low memory

Do not just restart it. Read the table, check free memory, clean up what you left running, and tell the owner what happened.

This skill does not give permission to stop other sessions' work. Ask the owner.

A table to copy is in [heavy-jobs.md](../../templates/heavy-jobs.md).

## Learned

Format: `- YYYY-MM-DD (who): what happened, what to do now`
