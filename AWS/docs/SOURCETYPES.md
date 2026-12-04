# AWS sourcetype inventory

| CyberWatch sourcetype | Typical payload | Notes |
|----------------------|-----------------|-------|
| `aws:cloudtrail` | CloudTrail JSON (or gzip→JSON) | `eventName`, `userIdentity`, `sourceIPAddress` |
| `aws:cloudtrail:lake` | CloudTrail Lake query rows | JSON |
| `aws:cloudwatch` | CloudWatch Events / EventBridge | JSON |
| `aws:cloudwatch:metric` | CloudWatch metrics | JSON |
| `aws:cloudwatch:guardduty` | GuardDuty via CW | JSON |
| `aws:cloudwatchlogs:guardduty` | GuardDuty via CW Logs | JSON |
| `aws:cloudwatchlogs:vpcflow` | VPC Flow from CW Logs | space-delimited / JSON envelope |
| `aws:cloudwatchlogs:vpcflow:metric` | Aggregated VPC flow metrics | |
| `aws:config` | Config snapshot / history | JSON |
| `aws:config:notification` | Config notifications | JSON |
| `aws:config:rule` | Config rules evaluation | JSON |
| `aws:description` | AWS resource description inventory | JSON |
| `aws:metadata` | Account / region metadata | JSON |
| `aws:s3` | Generic S3 object / event JSON | |
| `aws:s3:accesslogs` | S3 server access logs | space-delimited |
| `aws:s3:csv` | S3 CSV objects | INDEXED_EXTRACTIONS=CSV |
| `aws:elb:accesslogs` | Classic / ALB / NLB access logs | space-delimited |
| `aws:cloudfront:accesslogs` | CloudFront access logs | space-delimited |
| `aws:securityhub:finding` | Security Hub findings | JSON |
| `aws:inspector` | Inspector findings (v1) | JSON |
| `aws:inspector:v2:findings` | Inspector v2 findings | JSON |
| `aws:accessanalyzer:finding` | IAM Access Analyzer | JSON |
| `aws:billing` | Billing / cost rows | JSON |
| `aws:billing:cur` | Cost and Usage Report | CSV/JSON |
| `aws:billing:cur:digest` | CUR digest | |
| `aws:sqs` | SQS message bodies | often JSON |
| `aws:asl` | Application Signal / ASL | JSON |
| `aws:firehose:json` | Kinesis Firehose JSON | |
| `aws:firehose:text` | Firehose text | |
| `aws:firehose:cloudwatchevents` | Firehose CW Events | JSON |
| `aws:kinesis` *(alias → firehose/json or cloudwatch)* | Kinesis stream JSON | use `aws:firehose:json` or `aws:cloudwatch` |
| `aws:transitgateway:flowlogs` | TGW flow logs | space-delimited / JSON |
| `ocsf:aws:cloudtrail` | OCSF-normalized CloudTrail | JSON |
| `ocsf:aws:vpcflow` | OCSF VPC flow | JSON |
| `ocsf:aws:securityhub:finding` | OCSF Security Hub | JSON |
| `ocsf:aws:waf` | OCSF WAF | JSON |
| `ocsf:aws:eks:audit` | OCSF EKS audit | JSON |
| `ocsf:aws:route53resolver` | OCSF Route53 Resolver | JSON |
| `cw:aws:collector:log` | Modular-input / collector logs | multiline |

## Suggested datastore

Use datastore `aws` (or per-service `aws_cloudtrail`, `aws_vpcflow`) configured on Index Manager.
