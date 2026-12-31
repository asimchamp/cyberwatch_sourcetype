# Windows sourcetype inventory

| CyberWatch sourcetype | Typical payload | Notes |
|----------------------|-----------------|-------|
| `XmlWinEventLog` | JSON agent envelope or native log | JSON envelope; channel is in `source`; EventCode/signature/action from Windows parsing knowledge |
| `WinEventLog` | JSON agent envelope or native log | Classic Windows Event Log format |
| `WinEventLog:Security` | JSON agent envelope or native log | Legacy Security channel sourcetype |
| `WinEventLog:System` | JSON agent envelope or native log | Legacy System channel sourcetype |
| `WinEventLog:Application` | JSON agent envelope or native log | Legacy Application channel sourcetype |
| `WinEventLog:Setup` | JSON agent envelope or native log | Legacy Setup channel sourcetype |
| `WinEventLog:ForwardedEvents` | JSON agent envelope or native log | Legacy forwarded events sourcetype |
| `XmlWinEventLog:Security` | JSON agent envelope or native log | XML Security events (legacy channel sourcetype) |
| `XmlWinEventLog:System` | JSON agent envelope or native log | XML System events (legacy channel sourcetype) |
| `XmlWinEventLog:Application` | JSON agent envelope or native log | XML Application events (legacy channel sourcetype) |
| `XmlWinEventLog:Setup` | JSON agent envelope or native log | XML Setup events (legacy channel sourcetype) |
| `XmlWinEventLog:ForwardedEvents` | JSON agent envelope or native log | XML forwarded events (legacy channel sourcetype) |
| `WMI:WinEventLog:Security` | JSON agent envelope or native log | WMI-collected Security events |
| `WMI:WinEventLog:System` | JSON agent envelope or native log | WMI-collected System events |
| `WMI:WinEventLog:Application` | JSON agent envelope or native log | WMI-collected Application events |
| `ActiveDirectory` | JSON agent envelope or native log | Active Directory inventory and directory events |
| `MSAD:NT6:Health` | JSON agent envelope or native log | Directory health |
| `MSAD:NT6:SiteInfo` | JSON agent envelope or native log | Site information |
| `MSAD:NT6:Replication` | JSON agent envelope or native log | Replication status |
| `MSAD:NT6:Netlogon` | JSON agent envelope or native log | Netlogon statistics |
| `MSAD:NT6:DNS` | JSON agent envelope or native log | Directory DNS |
| `MSAD:SubnetAffinity` | JSON agent envelope or native log | Subnet affinity |
| `Perfmon:CPU` | JSON agent envelope or native log | Perfmon CPU counters |
| `Perfmon:Memory` | JSON agent envelope or native log | Perfmon Memory counters |
| `Perfmon:LogicalDisk` | JSON agent envelope or native log | Perfmon LogicalDisk counters |
| `Perfmon:Network` | JSON agent envelope or native log | Perfmon Network counters |
| `Perfmon:Processor` | JSON agent envelope or native log | Perfmon Processor counters |
| `Perfmon:System` | JSON agent envelope or native log | Perfmon System counters |
| `PerfmonMk:CPU` | JSON agent envelope or native log | PerfmonMk CPU counters |
| `PerfmonMk:Memory` | JSON agent envelope or native log | PerfmonMk Memory counters |
| `PerfmonMk:LogicalDisk` | JSON agent envelope or native log | PerfmonMk LogicalDisk counters |
| `PerfmonMk:Network` | JSON agent envelope or native log | PerfmonMk Network counters |
| `PerfmonMk:Processor` | JSON agent envelope or native log | PerfmonMk Processor counters |
| `PerfmonMk:System` | JSON agent envelope or native log | PerfmonMk System counters |
| `WMI:Service` | JSON agent envelope or native log | Windows services inventory |
| `WMI:Uptime` | JSON agent envelope or native log | System uptime |
| `WMI:UserAccounts` | JSON agent envelope or native log | Local user accounts |
| `WMI:Version` | JSON agent envelope or native log | Windows version |
| `DhcpSrvLog` | JSON agent envelope or native log | Windows DHCP server log |
| `WindowsUpdateLog` | JSON agent envelope or native log | Windows Update log |
| `fs_notification` | JSON agent envelope or native log | File system change notification |
