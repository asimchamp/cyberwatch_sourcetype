# cyberwatch_sourcetype

Reusable **CyberWatch** sourcetype / parsing knowledge packs.

Each cloud or vendor family lives in its own folder with CyberWatch-native
`props.conf`, `transforms.conf`, `tags.conf`, and `eventtypes.conf` that can be
dropped under `etc/apps/<pack>/default/` on a CyberWatch install.

## Packs

| Pack | Path | Status |
|------|------|--------|
| Azure / Microsoft cloud logs | [`Azure/`](Azure/) | v0.1 |
| AWS cloud logs | [`AWS/`](AWS/) | v0.1 |
| Windows endpoint logs | [`Windows/`](Windows/) | v0.2 |

## Install on a CyberWatch node

```bash
# Azure
rsync -a Azure/default/  /opt/cyberwatch/etc/apps/cw_azure_sourcetypes/default/
rsync -a Azure/lookups/  /opt/cyberwatch/etc/apps/cw_azure_sourcetypes/lookups/
rsync -a Azure/metadata/ /opt/cyberwatch/etc/apps/cw_azure_sourcetypes/metadata/

# AWS
rsync -a AWS/default/  /opt/cyberwatch/etc/apps/cw_aws_sourcetypes/default/
rsync -a AWS/lookups/  /opt/cyberwatch/etc/apps/cw_aws_sourcetypes/lookups/
rsync -a AWS/metadata/ /opt/cyberwatch/etc/apps/cw_aws_sourcetypes/metadata/

# Windows
rsync -a Windows/default/  /opt/cyberwatch/etc/apps/cw_windows_sourcetypes/default/
rsync -a Windows/lookups/  /opt/cyberwatch/etc/apps/cw_windows_sourcetypes/lookups/
rsync -a Windows/metadata/ /opt/cyberwatch/etc/apps/cw_windows_sourcetypes/metadata/

cd /opt/cyberwatch && ./bin/cyberwatch restart
```

## Licensing

These packs are **original CyberWatch configurations** for cloud and Windows log shapes.
They are **not** a redistribution of any third-party SIEM technical add-on.

Do **not** commit proprietary third-party add-on trees (binaries, Python SDKs, or
licensed `.conf` from other vendors) into this repository.
