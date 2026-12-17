# Infrastructure explorer policy and role

The module will create a role with an inline policy to allow Coralogix integration to scrape AWS infrastructure metadata.

## Fields

| Parameter | Description | Default Value | Required |
|-----------|-------------|---------------|----------|
| CoralogixRegion | The Alias for the Coralogix region, possible options are [US1, US2, US3, gov1, EU1, EU2, AP1, AP2, AP3, dev, staging, custom]. `gov1` in a commercial (`aws`) account trusts the bridge role `coralogix-ingestion-gov1` in `628155959625` | EU1 | :heavy_check_mark: |
| RoleName | The name of the role that template will create in your AWS account | n\a | :heavy_check_mark: |
| CustomAWSAccountId | In case you want to use a custom coralogix account, enter the aws account id that you want to use. | n\a | |
| CoralogixCompanyId | Your coralogix account company ID, will be used for security validation. | n\a | :heavy_check_mark: |
| ExternalIdSecret | Enter only the secret, at least 16 characters using letters (A–Z, a–z), digits or `_+=,.:/-`. The template appends `@` and `CoralogixCompanyId`. | n/a | :heavy_check_mark: |

Run the following command to deploy the integration:

```sh
aws cloudformation deploy --capabilities CAPABILITY_IAM  CAPABILITY_NAMED_IAM --template-file template.yaml --stack-name <the name of the stack that will be deploy in aws> --parameter-overrides CoralogixRegion=<coralogix account region> RoleName=<name of the role> ExternalIdSecret=<external id secret part> CoralogixCompanyId=<coralogix company id>
```

Get the ARN and ExternalId of the role:

```sh
aws cloudformation describe-stacks --stack-name <the name of the stack that will be deploy in aws> --query "Stacks[0].Outputs" --output table
```

## Upgrading to integration version 1.1.0 or later

Use the stack's full `ExternalId` output (`<secret>@<company_id>`) in **External Id** in Coralogix. The company ID must match the team using the integration.

If the ID is missing, the secret is shorter than 16 characters, or the company ID is wrong, update the existing stack with this template and corrected parameters first. Changing the ID changes the role's trust policy. Update Coralogix immediately afterward to avoid interrupting collection. Editing only the value in Coralogix will cause AWS to reject it.
