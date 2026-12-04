# cyberwatch_sourcetype

Reusable **CyberWatch** sourcetype / parsing knowledge packs.

Each cloud or vendor family lives in its own folder (e.g. `Azure/`) with CyberWatch-native
`props.conf`, `transforms.conf`, `tags.conf`, and `eventtypes.conf` that can be dropped under
`etc/apps/<pack>/default/` on a CyberWatch install.

## Packs

| Pack | Path | Status |
|------|------|--------|
| Azure / Microsoft cloud logs | [`Azure/`](Azure/) | v0.1 |

## Install on a CyberWatch node

```bash
# Example: Azure pack → etc/apps/cw_azure_sourcetypes
rsync -a Azure/default/ /opt/cyberwatch/etc/apps/cw_azure_sourcetypes/default/
rsync -a Azure/lookups/ /opt/cyberwatch/etc/apps/cw_azure_sourcetypes/lookups/
rsync -a Azure/metadata/ /opt/cyberwatch/etc/apps/cw_azure_sourcetypes/metadata/
# Reload knowledge
kill -HUP $(pgrep -f cyberwatchd | head -1)
# or: cd /opt/cyberwatch && ./bin/cyberwatch restart
```

## Licensing

These packs are **original CyberWatch configurations** for Azure / Microsoft log shapes.
They are **not** a redistribution of any third-party SIEM technical add-on.

Do **not** commit proprietary third-party add-on trees (binaries, Python SDKs, or licensed
`.conf` from other vendors) into this repository.
