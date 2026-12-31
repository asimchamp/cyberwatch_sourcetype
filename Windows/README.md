# Windows sourcetype pack (CyberWatch)

CyberWatch parsing for Windows Event Log, Sysmon, PowerShell, Defender,
directory, DHCP, Perfmon, and WMI inventory events collected by the CyberWatch
Windows service.

## Layout

```
Windows/
├── README.md
├── docs/SOURCETYPES.md
├── default/
│   ├── app.conf
│   ├── props.conf
│   ├── transforms.conf
│   ├── tags.conf
│   ├── eventtypes.conf
│   └── inputs.conf
├── lookups/
└── metadata/default.meta
```

## Design notes

- Default collection uses sourcetype `XmlWinEventLog` and source `XmlWinEventLog:<channel>`.
- Channel knowledge lives on `source::XmlWinEventLog:<channel>` stanzas and applies at search time.
- Agent payloads are JSON. Nested XML `_raw` still feeds EventCode, signature, action, and CIM aliases.
- Lookups map EventCode to signature, severity, and action.

Install through Sourcetype Studio Catalog, or copy `default/`, `lookups/`, and `metadata/` into `etc/apps/cw_windows_sourcetypes/` and restart CyberWatch.
