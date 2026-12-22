# Changelog

## infrastructure explorer

### 0.0.11 / 22.12.2026 Name the role in the output descriptions

- [fix] The `CoralogixAwsMetricsRoleArn` and `ExternalId` outputs describe the Infrastructure Explorer role instead of the AWS Metrics role. The output keys stay, so stacks and scripts that read them by name are unaffected.

### 0.0.10 / 20.12.2026 Add RDS describe permissions

- [update] Add `CoralogixDescribeRdsPolicy` granting `rds:DescribeDBInstances`, required to scan RDS instances

### 0.0.9 / 15.12.2026 External ID validation

- Require at least 16 characters in `ExternalIdSecret` to match integration version 1.1.0 and later.

### 0.0.8 / 26.11.2026 gov1 from commercial accounts

- [update] With `gov1` in a commercial (`aws`) account, trust the bridge role `coralogix-ingestion-gov1` in `628155959625` instead of GovCloud account `309801239943`
- [update] `CoralogixCompanyId` must not be empty, so the trust policy's `sts:ExternalId` is always `<ExternalIdSecret>@<CoralogixCompanyId>`

### 0.0.7 / 18.11.2026 Add GovCloud (gov1) region

- [update] Add `gov1` to `CoralogixRegion`, trusting `coralogix-ingestion-gov1` in AWS GovCloud account `309801239943`
- [update] Use `${AWS::Partition}` in the trust principal ARN so the role deploys in `aws-us-gov`

### 0.0.6 / 5.11.2026 Add US3 region

- [update] Add `US3` to `CoralogixRegion`, trusting `coralogix-ingestion-us3` in AWS account `826308361216`

### 0.0.5 /4.9.2025 Add output to the role that the module will create

- [update] Add output `ExternalId` to the role that the module will create
- [update] Add validation to `ExternalIdSecret`, must not be empty`
- [update] Improve readme with example of how to get the ARN and ExternalId of the role

### 0.0.4 / 3.9.2025
* [update] Normalize naming to infrastructure explorer
* [update] Add external id and make it similar to metrics integration policy

### 0.0.3 / 30.9.2024
* [update] Add ec2:DescribeNetworkInterfaces
* 
### 0.0.2 / 2.9.2024
* [update] Add option to run module in AP3 region

### 0.0.1 / 31.7.2024
* [New] Create the module
