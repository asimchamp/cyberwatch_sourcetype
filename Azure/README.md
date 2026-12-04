# Azure sourcetype pack (CyberWatch)

CyberWatch-native parsing for Azure Monitor, Entra ID (AAD), Activity Log, Resource logs,
Event Hub, storage diagnostics, VM inventory JSON, security alerts, KQL results, and related
operational sourcetypes.

## Layout

```
Azure/
├── README.md
├── docs/
│   └── SOURCETYPES.md          # Sourcetype inventory + expected shapes
├── default/
│   ├── app.conf
│   ├── props.conf
│   ├── transforms.conf
│   ├── tags.conf
│   ├── eventtypes.conf
│   └── inputs.conf             # Input stanza templates (documentation)
├── lookups/                    # Optional CSV enrichment (CyberWatch-authored)
└── metadata/
    └── default.meta
```

## Design notes

- Prefer **JSON** `INDEXED_EXTRACTIONS` / `KV_MODE = json` for Azure Monitor and ARM inventory payloads.
- Resource IDs use `REPORT-cw_azure_resource_id` → subscription / resource group / provider / name.
- Sourcetype names use the community `azure:monitor:*` family plus `cw:azure:*` for CyberWatch-owned names.
- Legacy `mscs:*` names are listed in `docs/SOURCETYPES.md` as **ingest aliases** only — map them at input time to the CyberWatch names in this pack.

## What this pack is not

This is **not** a port of any proprietary SIEM technical add-on. Do not copy licensed third-party
`props.conf` / `transforms.conf` / Python modular inputs into this tree.
