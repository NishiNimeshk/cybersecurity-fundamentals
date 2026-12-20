# Lab 001: Windows system investigation

## Objective
Inspect hardware, operating system and resource utilization using read-only commands and Task Manager.

## Procedure
```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
Get-CimInstance Win32_ComputerSystem | Select-Object TotalPhysicalMemory
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, HealthStatus
Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 5 Name, Id, WorkingSet64
```
Open Task Manager and observe CPU and memory while launching Chrome.

## Completion
All seven checklist tasks marked complete by learner. Actual command outputs and hardware specifications were not supplied and are not independently verified.

## Security takeaway
Resource utilization alone does not establish malicious activity.
