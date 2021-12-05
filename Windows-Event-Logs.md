# Windows Event Logs

## Task 4

### Question 1

Answer the following questions using the [online](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/Get-WinEvent?view=powershell-7.1) help documentation for Get-WinEvent

Answer: `No answer needed`

### Question 2

Execute the command from Example 1 (as is). What are the names of the logs related to OpenSSH?

`Get-WinEvent -ListLog *`

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/windows_event_logs/4.2.png?raw=true)

Answer: `OpenSSH/Admin,OpenSSH/Operational`

### Question 3

Execute the command from Example 7. Instead of the string `*Policy*` search for `*PowerShell*`. What is the name of the 3rd log provider?

`Get-WinEvent -ListProvider *Powershell*`

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/windows_event_logs/4.3.png?raw=true)

Answer: `Microsoft-Windows-PowerShell-DesiredStateConfiguration-FileDownloadManager`

### Question 4

Execute the command from Example 8. Use Microsoft-Windows-PowerShell as the log provider. How many event ids are displayed for this event provider?

`(Get-WinEvent -ListProvider Microsoft-Windows-PowerShell).Events | Format-Table Id, Description  | Measure-Object`

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/windows_event_logs/4.4.png?raw=true)

Answer: `192`

### Question 5

How do you specify the number of events to display?

Answer: `-MaxEvents`

### Question 6

How do you specify the number of events to display?

Answer: `4`