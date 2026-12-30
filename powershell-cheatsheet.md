# PowerShell cheatsheet

Run PowerShell as administrator for anything that changes the system. Server names and paths are placeholders.

## Discover

~~~powershell
Get-Command *service*                 # find commands
Get-Help Get-Service -Examples        # built-in help with examples
Get-Service | Get-Member              # what properties an object has
$PSVersionTable                       # PowerShell version
~~~

## Services

~~~powershell
Get-Service | Where-Object Status -eq 'Stopped' | Where-Object StartType -eq 'Automatic'
Get-Service -Name Spooler | Format-List *
Restart-Service -Name Spooler
Set-Service -Name Spooler -StartupType Manual
Get-CimInstance Win32_Service -Filter "Name='Spooler'" | Select-Object Name, StartName, PathName
~~~

## Processes

~~~powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Name, Id, CPU, WS
Get-Process -Name notepad | Stop-Process
Get-Process | Sort-Object WS -Descending | Select-Object -First 5 Name, @{n='MemMB';e={[int]($_.WS/1MB)}}
~~~

## Event logs

~~~powershell
# Errors and warnings from the System log in the last 24 hours
Get-WinEvent -FilterHashtable @{LogName='System'; Level=1,2,3; StartTime=(Get-Date).AddHours(-24)} |
    Select-Object TimeCreated, Id, ProviderName, Message -First 20

# Failed logons (needs an elevated shell)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 10

# Application log entries from one source
Get-WinEvent -FilterHashtable @{LogName='Application'; ProviderName='MyApp'} -MaxEvents 20
~~~

## Files, logs and disks

~~~powershell
Get-PSDrive -PSProvider FileSystem                    # free and used space per drive
Get-ChildItem C:\Logs -Recurse -File |
    Sort-Object Length -Descending | Select-Object -First 10 FullName, @{n='MB';e={[int]($_.Length/1MB)}}
Get-Content C:\Logs\app.log -Tail 50 -Wait            # like tail -f
Select-String -Path C:\Logs\*.log -Pattern 'ERROR' | Select-Object -First 20
Get-ChildItem C:\Logs -Filter *.log | Where-Object LastWriteTime -lt (Get-Date).AddDays(-30)
~~~

## Networking

~~~powershell
Test-NetConnection app-server-01 -Port 443            # is the port reachable?
Resolve-DnsName example.com
Get-NetTCPConnection -State Listen | Sort-Object LocalPort
Get-NetTCPConnection -State Established | Group-Object RemoteAddress | Sort-Object Count -Descending | Select-Object -First 5
Get-NetIPAddress -AddressFamily IPv4
~~~

## Scheduled tasks

~~~powershell
Get-ScheduledTask | Where-Object State -ne 'Disabled' | Select-Object TaskName, State
Get-ScheduledTaskInfo -TaskName 'NightlyCleanup'      # last run time and result

$action  = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-NoProfile -File C:\Scripts\cleanup.ps1'
$trigger = New-ScheduledTaskTrigger -Daily -At 3am
Register-ScheduledTask -TaskName 'NightlyCleanup' -Action $action -Trigger $trigger
~~~

## Remote machines

~~~powershell
Invoke-Command -ComputerName app-server-01 -ScriptBlock { Get-Service W3SVC }
Enter-PSSession -ComputerName app-server-01           # interactive remote shell
~~~

## Users and groups

~~~powershell
Get-LocalUser
Get-LocalGroupMember -Group 'Administrators'
Get-ADUser -Identity jdoe -Properties LastLogonDate   # needs the ActiveDirectory module
~~~

## Writing safe scripts

~~~powershell
Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'                       # make errors stop the script
try {
    Restart-Service -Name Spooler
} catch {
    Write-Error "Restart failed: $_"
    exit 1
}
~~~

- Use `-WhatIf` on commands that change things (`Remove-Item -WhatIf`) to preview them first.
- Filter early (`Where-Object`, `-Filter`) and format late (`Format-Table` is only for display, not for passing data on).
- Never store passwords in a script; use `Get-Credential` or a secret store.
