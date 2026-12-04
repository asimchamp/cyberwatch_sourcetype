# Azure sourcetype inventory

| CyberWatch sourcetype | Typical payload | Notes |
|----------------------|-----------------|-------|
| `azure:monitor:aad` | Entra ID / AAD audit & sign-in JSON | Flatten nested JSON |
| `azure:monitor:activity` | Azure Activity Log | `operationName`, `caller`, `status` |
| `azure:monitor:resource` | Diagnostic / resource logs | category + operationName |
| `cw:azure:eventhub` | Event Hub captured events | Often nested JSON body |
| `cw:azure:audit` | Azure audit trail JSON | |
| `cw:azure:security:alert` | Defender / Security Center alerts | |
| `cw:azure:security:recommendation` | Security recommendations | |
| `cw:azure:resource:vm` | ARM virtualMachine inventory | |
| `cw:azure:resource:nic` | networkInterfaceCard | |
| `cw:azure:resource:vnet` | virtualNetwork | |
| `cw:azure:resource:pip` | publicIPAddress | |
| `cw:azure:resource:nsg` | securityGroup / NSG | |
| `cw:azure:resource:disk` | managed disk | |
| `cw:azure:resource:image` | image | |
| `cw:azure:resource:snapshot` | snapshot | |
| `cw:azure:resource:rg` | resourceGroup | |
| `cw:azure:resource:subscription` | subscriptions | |
| `cw:azure:resource:topology` | topology graph JSON | |
| `cw:azure:resource:graph` | Resource Graph rows | |
| `cw:azure:storage:table` | Storage table entities | |
| `cw:azure:storage:blob:json` | Blob / diagnostics JSON | |
| `cw:azure:storage:blob:xml` | Blob XML logs | LINE_BREAKER for XML |
| `cw:azure:vm:metrics` | VM metric samples | |
| `cw:azure:metrics` | Azure Monitor metrics | |
| `cw:azure:metrics:events` | Metric alert / event wrappers | |
| `cw:azure:kql` | Log Analytics / KQL row JSON | |
| `cw:azure:kql:stats` | Aggregated KQL stats | |
| `cw:azure:consumption:billing` | Cost / billing rows | |
| `cw:azure:consumption:reservation` | Reservation recommendations | |
| `cw:azure:vnet:flow` | NSG / VNet flow logs | |
| `ms:o365:management` | Microsoft 365 management API audit | Kept for O365 pipeline parity |
| `cw:azure:collector:log` | Modular-input / collector stdout | Multiline timestamped logs |

## Suggested ingest aliases (map at input)

| Incoming / legacy name | Map to |
|------------------------|--------|
| `mscs:azure:eventhub` | `cw:azure:eventhub` |
| `mscs:azure:audit` | `cw:azure:audit` |
| `mscs:azure:security:alert` | `cw:azure:security:alert` |
| `mscs:azure:security:recommendation` | `cw:azure:security:recommendation` |
| `mscs:resource:virtualMachine` | `cw:azure:resource:vm` |
| `mscs:resource:networkInterfaceCard` | `cw:azure:resource:nic` |
| `mscs:resource:virtualNetwork` | `cw:azure:resource:vnet` |
| `mscs:resource:publicIPAddress` | `cw:azure:resource:pip` |
| `mscs:resource:securityGroup` | `cw:azure:resource:nsg` |
| `mscs:resource:disk` | `cw:azure:resource:disk` |
| `mscs:resource:image` | `cw:azure:resource:image` |
| `mscs:resource:snapshot` | `cw:azure:resource:snapshot` |
| `mscs:resource:resourceGroup` | `cw:azure:resource:rg` |
| `mscs:resource:subscriptions` | `cw:azure:resource:subscription` |
| `mscs:resource:topology` | `cw:azure:resource:topology` |
| `mscs:resource:resourceGraph` | `cw:azure:resource:graph` |
| `mscs:storage:table` | `cw:azure:storage:table` |
| `mscs:storage:blob:json` | `cw:azure:storage:blob:json` |
| `mscs:storage:blob:xml` | `cw:azure:storage:blob:xml` |
| `mscs:vm:metrics` | `cw:azure:vm:metrics` |
| `mscs:metrics` | `cw:azure:metrics` |
| `mscs:metrics:events` | `cw:azure:metrics:events` |
| `mscs:kql` | `cw:azure:kql` |
| `mscs:kql:stats` | `cw:azure:kql:stats` |
| `mscs:consumption:billing` | `cw:azure:consumption:billing` |
| `mscs:consumption:reservation:recommendation` | `cw:azure:consumption:reservation` |
| `mscs:vnet:flow` | `cw:azure:vnet:flow` |
