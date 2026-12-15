# Changelog

## AwsMetrics

### 15.12.2026 External ID validation

- Require at least 16 characters in `ExternalIdSecret` to match integration version 1.1.0 and later.

### 26.11.2026 gov1 from commercial accounts

- With `gov1` in a commercial (`aws`) account, trust the bridge role `coralogix-ingestion-gov1` in `628155959625` instead of GovCloud account `309801239943`
- `CoralogixCompanyId` must not be empty, so the trust policy's `sts:ExternalId` is always `<ExternalIdSecret>@<CoralogixCompanyId>`

### 18.11.2026 Add GovCloud (gov1) region

- Add `gov1` to `CoralogixRegion`, trusting `coralogix-ingestion-gov1` in AWS GovCloud account `309801239943`
- Use `${AWS::Partition}` in the trust principal ARN so the role deploys in `aws-us-gov`

### 5.11.2026 Add US3 region

- Add `US3` to `CoralogixRegion`, trusting `coralogix-ingestion-us3` in AWS account `826308361216`

### 4.9.2025 Add output to the role that the module will create

- Add output `ExternalId` to the role that the module will create
- Add validation to `ExternalIdSecret`, must not be empty
- Improve readme with example of how to get the ARN and ExternalId of the role


### 22.1.2025 - Breaking changes to be able to tie role to specific company

- Add validation to `ExternalIdSecret`, must be a valid pattern of `[\w+=,.:\/-]*`
- Add validation to `CustomerAccountId`, must be a valid pattern of `[0-9]*`
  - This does not mean that the role would not work for another `CustomerAccountId`, but you should
    be aware of, that it may stop working for non matching `CustomerAccountId` in the near future.
- rename `ExternalId` to `ExternalIdSecret`
- rename `CustomAccountId` to `CustomAWSAccountId`
- rename `AWSAccount` to `CoralogixRegion`

### 12.12.2024 New permissions, that would allow integration to get data from Amazon ElastiCache API

- Added permissions to the policy:

    ```cloudformation
    - elasticache:DescribeCacheClusters
    - elasticache:ListTagsForResource
    ```

### 27.11.2024 Fix CustomAccountId field name for custom account and align template description

### 18.10.2024 Fix rds:ListTagsForResource permission

### 30.9.2024 Make the policy more secure by adding more specific permissions and not using `*` in the policy

### 25.9.2024 New permission to be able to get RDS and EC2 instance metadata like allocated memory, CPU, etc

### 6.9.2024 New permission for ECS enhanced monitoring

### 2.9.2024 Enable ap3 as allowed value in AWSAccount

### 19.8.2024 New permission for RDS enhanced monitoring & add support for new environment ap3

### 7.8.2024 Add output to the role that the module will create

### 10.7.2024 Depend on specific role to make it more secure & pass wiz security check

### 2.7.2024 New permissions for future convenience, we would be adding calls that need these permissions in near future

- Add permissions to the policy:

    ```cloudformation
    - apigateway:GET
    - autoscaling:DescribeAutoScalingGroups
    - aps:ListWorkspaces
    - dms:DescribeReplicationInstances
    - dms:DescribeReplicationTasks
    - ec2:DescribeTransitGatewayAttachments
    - ec2:DescribeSpotFleetRequests
    - storagegateway:ListGateways
    - storagegateway:ListTagsForResource
    ```

### 23.4.2024 New permission needed

- Add permission `cloudwatch:GetMetricData` to the policy

### 11.4.2024 🚀 New components 🚀

- Create metrics integration module
