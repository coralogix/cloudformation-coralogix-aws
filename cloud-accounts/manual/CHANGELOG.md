# Changelog

## [2.0.1] - 2026-12-15

### Changed

- The role's `CoralogixCloudAccountTemplateVersion` tag is `2`, matching the major version; 2.0.0 left it at `1`.
- Tag the role with `CreatedByStackArn`, the ARN of the stack that created it, so the stack and its region can be found from the role.
- The `ExternalIdSecret` description says to copy the secret from Coralogix when updating the stack.

## [2.0.0] - 2026-12-08

### Changed

- `ExternalIdSecret` is required, at least 16 characters, and the role's trust policy always requires the external ID `<ExternalIdSecret>@<CoralogixCompanyId>`. Coralogix generates the secret and passes it in the stack launch link. The `ExternalId` output is always present.
- Updating a stack created without `ExternalIdSecret` needs a secret and adds the condition to its role: enter the stack's `ExternalId` output in the Coralogix cloud account, or Coralogix can no longer assume the role.

## [1.1.0] - 2026-11-05

### Added

- Add `US3` to `CoralogixRegion`, trusting `coralogix-ingestion-us3` in AWS account `826308361216`.

## [1.0.0] - 2026-07-15

### Added

- Add the one-time Manual cloud account bootstrap role with AWS `ReadOnlyAccess`, `AWSResourceExplorerFullAccess`, Coralogix region mapping, custom endpoint parameters, and optional external ID support.
- Tag the role with `CoralogixCloudAccountTemplateVersion` value `1` for Manual onboarding.

Manual and Automatic template versions are independent release lines. Both templates use the `CoralogixCloudAccountTemplateVersion` IAM tag, and integrations-service interprets its integer value together with the account permission mode.
