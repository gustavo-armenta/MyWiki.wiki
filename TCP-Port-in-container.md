You might see this error in windows events
```
Log Name:      System
Source:        Tcpip
Date:          3/4/2013 9:24:27 PM
Event ID:      4231
Task Category: None
Level:         Warning
Description:
A request to allocate an ephemeral port number from the global TCP port space has failed due to all such ports being in use.
```

You can fix it by running this commands in the Host
```
Registry Fix
Get-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Services\WinNat -Name PortChunkSize
Set-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Services\WinNat -Name PortChunkSize -Value 2048
Restart-Computer
You should restart one computer at a time from the cluster every 5 minutes so Service Fabric keeps healthy
```
