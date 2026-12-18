# Changelog

## coralogix-eventbridge-policy

### 1.0.0 / 08.12.2026
* [Breaking] New required parameters `CoralogixCompanyId` and `ExternalIdSecret` (at least 16 characters). The role's trust policy always requires the external ID `<ExternalIdSecret>@<CoralogixCompanyId>`, also returned as the new `ExternalId` output. Coralogix generates the secret and passes it in the stack launch link.
* [Breaking] Updating a stack created without these parameters adds the condition to its role: enter the stack's `ExternalId` output in the Coralogix EventBridge webhook, or Coralogix can no longer assume the role.

### 0.0.5 / 02.09.2024
* [update] Add support for new region ap3.

### 0.0.4 / 09.01.2023
* [update] Add role name.

### 0.0.3 / 03.01.2023
* [update] Fix description.

### 0.0.2 / 03.01.2023
* [update] Update to take into account roles and policies.

### 0.0.1 / 22.12.2023
* [update] Add first version
<!-- To add a new entry write: -->
<!-- ### version / full date -->
<!-- * [Update/Bug fix] message that describes the changes that you apply -->
