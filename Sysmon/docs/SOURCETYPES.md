# Sourcetype inventory

| CyberWatch sourcetype | Typical payload | Notes |
|----------------------|-----------------|-------|
| `XmlWinEventLog` | JSON agent envelope with Sysmon XML `_raw` | Channel knowledge on source::XmlWinEventLog:Microsoft-Windows-Sysmon/Operational |
| `XmlWinEventLog:Microsoft-Windows-Sysmon/Operational` | Sysmon XML or JSON | Renamed to XmlWinEventLog at ingest |
