# AWS sourcetype pack (CyberWatch)

CyberWatch-native parsing for CloudTrail, CloudWatch / VPC Flow, Config, S3 / ELB /
CloudFront access logs, GuardDuty, Security Hub, Inspector, billing, Firehose, SQS,
Transit Gateway flow, and OCSF-shaped AWS logs.

## Layout

```
AWS/
├── README.md
├── docs/
│   └── SOURCETYPES.md
├── default/
│   ├── app.conf
│   ├── props.conf
│   ├── transforms.conf
│   ├── tags.conf
│   ├── eventtypes.conf
│   └── inputs.conf
├── lookups/
└── metadata/
    └── default.meta
```

## Design notes

- Prefer **JSON** extraction for API / control-plane logs (`aws:cloudtrail`, Config, GuardDuty, Security Hub).
- Prefer **space/CSV-oriented** KV or LINE_BREAKER for classic access / VPC flow text logs.
- Common AWS account / region / ARN helpers live in `transforms.conf`.
- Sourcetype names keep the community `aws:*` and `ocsf:aws:*` families for pipeline parity.

## What this pack is not

This is **not** a port of any proprietary SIEM technical add-on. Do not copy licensed
third-party `props.conf` / modular-input Python into this tree.
