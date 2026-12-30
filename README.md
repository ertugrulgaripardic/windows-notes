# windows-notes

Notes on Windows Server administration and PowerShell for operations work. Reference notes; server names and paths are placeholders.

## Contents

| File | What's inside |
|---|---|
| [powershell-cheatsheet.md](powershell-cheatsheet.md) | PowerShell commands for services, event logs, processes, networking, disks, scheduled tasks |

## Concepts I use most

| Topic | Short explanation |
|---|---|
| Services | Background programs managed by the Service Control Manager (`services.msc`, `Get-Service`) |
| Event Viewer | Central log: `Application`, `System`, `Security` logs and per-application logs |
| Task Scheduler | Windows' cron: runs scripts on a schedule or on events |
| Registry | Hierarchical configuration store (`HKLM` = machine, `HKCU` = current user) |
| Active Directory | Directory of users, groups and computers; Group Policy applies settings to them |
| NTFS permissions | ACLs on files and folders; inherited from the parent by default |
| IIS | Microsoft's web server: sites, application pools, bindings |
| Windows Update | Patching; schedule restarts outside business hours |

## Troubleshooting order

1. **Is it up?** `Test-NetConnection host -Port 443`, `Get-Service <name>`
2. **What does the log say?** Event Viewer → `Get-WinEvent` filtered by time and level
3. **Resources:** CPU, memory, disk space (`Get-Counter`, `Get-PSDrive`, Task Manager / Resource Monitor)
4. **What changed?** Recent updates (`Get-HotFix`), installed software, scheduled tasks, deployments
5. **Permissions:** the account the service runs as, and its rights on the folder or share

## Useful built-in tools

| Tool | Use |
|---|---|
| `eventvwr.msc` | Event Viewer |
| `perfmon` | Performance counters and data collector sets |
| `resmon` | Live CPU, memory, disk and network per process |
| `taskschd.msc` | Task Scheduler |
| `compmgmt.msc` | Local users, shared folders, disk management |
| `netstat -ano` | Connections with owning process IDs |
| `ipconfig /all`, `nslookup` | IP configuration and DNS checks |

## Windows vs Linux (for people who know one)

| Task | Linux | Windows (PowerShell) |
|---|---|---|
| List processes | `ps aux` | `Get-Process` |
| Service status | `systemctl status x` | `Get-Service x` |
| Tail a log | `tail -f file` | `Get-Content file -Wait -Tail 50` |
| Search text | `grep pattern file` | `Select-String pattern file` |
| Disk usage | `df -h` | `Get-PSDrive -PSProvider FileSystem` |
| Listening ports | `ss -tulpn` | `Get-NetTCPConnection -State Listen` |
| Environment variable | `echo $VAR` | `$env:VAR` |
