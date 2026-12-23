# Changelog

## opentelemetry ecs-ec2
<!-- To add a new entry write: -->
<!-- ### version / full date -->
<!-- * [Update/Bug fix] message that describes the changes that you apply -->

### 1.0.14 / 2026-12-23
- [Feature] Added support for ECS Managed Instances, where the agent runs as an ECS Managed Daemon. Set `ComputeType` to `ManagedInstances` or `Both`, and `CapacityProviderArns` to the capacity providers to deploy to. The default, `EC2`, does not change existing deployments.
- [Feature] Added `ManagedInstancesSupervisedImageVersion` to set the supervised image version on ECS Managed Instances separately from `SupervisedImageVersion`.
- [Feature] Added `ManagedInstancesLogGroupName` to send the agent's own logs on ECS Managed Instances to CloudWatch.

### 1.0.13 / 2026-08-11
* [Update] Migrate Coralogix endpoints to the regional domain format `<region>.coralogix.com` (`coralogix.com`, `coralogix.us`, `coralogix.in`, `coralogixsg.com`, `cx498.coralogix.com` -> `eu1`/`us1`/`ap1`/`ap2`/`us2.coralogix.com`).
* [Feature] Add `US3` (`us3.coralogix.com`) as a supported `CoralogixRegion`.

### 1.0.12 / 2026-07-21
- [Update] Default `SupervisedImageVersion` is now `v0.11.0`.
- [Feature] Added `ProfilingInitialFallbackConfigs` so the main collector and profiling agents can use different initial fallback URLs. Both require `S3ConfigBucket` and must reference that bucket.

### 1.0.11 / 2026-07-13
- [Feature] Added supervised mode with embedded Supervisor configuration and `nop` startup configurations for both the main and profiling collectors. S3 remains available as an explicit profiling startup-config override.
- [Feature] Added optional S3 overrides for the collector and Supervisor configurations while keeping S3 required in collector mode.
- [Feature] Added `InitialFallbackConfigs`. In CloudFormation, fallback URLs must be written as one comma-separated value; the empty default configures no startup fallback.

### 1.0.10 / 2026-04-06
- [Bug fix] Fixed IAM S3 policies granting wildcard access when profiling is disabled (empty bucket param resolved to `arn:aws:s3:::/*`).
- [Update] Profiling S3 bucket ARNs are now conditionally included in IAM policies only when `ProfilingEnabled` is true.
- [Update] Added CloudFormation Rules to validate `ProfilingS3ConfigBucket` and `ProfilingS3ConfigKey` are non-empty when profiling is enabled.
- [Update] Moved profiling S3 parameters into the "Profiling Configuration" parameter group for consistency.

### 1.0.9 / 2026-03-17
- [Update] Removed `template-multi-config.yaml`; template now uses S3-only configuration (aligned with Coralogix UI deployment flow).
- [Update] Removed `examples` folder and `comprehensive-config.yaml`; canonical config is maintained in the [telemetry-shippers integration chart](https://github.com/coralogix/telemetry-shippers/tree/master/otel-ecs-ec2).
- [Update] README now links to integration chart config and reflects S3-only template parameters.

### 1.0.8 / 2026-03-16
- [Update] Added conditional profiling deployment using `ProfilingEnabled` with separate profiling task/service resources.
- [Update] Added profiling-specific parameters: `ProfilingS3ConfigBucket`, `ProfilingS3ConfigKey`, and `ProfilingMemory`.
- [Update] Added profiling task startup command and mounts for `debugfs`/`tracefs` with `service.profilesSupport` enabled.
- [Update] Extended IAM S3 read permissions (`GetObject`, `GetObjectVersion`, `ListBucket`) to support both config and profiling S3 buckets.

### 1.0.7 / 2025-10-09
- [Update] Split template into two versions: `template.yaml` (S3-only for UI integration) and `template-legacy.yaml` (full-featured for direct deployment)
- [Update] Changed environment variable from `PRIVATE_KEY` to `CORALOGIX_PRIVATE_KEY` for consistency

### 1.0.6 / 2025-07-28
- Added support for s3 provider to read otel config.
- TaskRoleARN is created by the template for Parameter Store and S3.
- Added examples folder with complate example config file.

### 1.0.5 / 2025-07-16
- Added spanmetrics pipline (enebaled by default) and traces/db, each have its own parameter.

### 1.0.4 / 2025-06-02
- Update memory default to 2GB

### 1.0.3 / 2025-05-20
- Added healthcheck to ECS task.

### 1.0.2 / 2025-03-25
- Add Head Sampling to traces of the ECS-EC2 integartion to reduce the initial data ingestion, provided parameters to disable and customize.


### 1.0.1 / 2025-03-15
- Updated default otel config for ECS-EC2 to use new otel collector metric syntax
- Added transform to remove unneeded labels from metrics added as of otel v0.119.0


### 1.0.0 / 2025-01-14
### 🛑 Breaking changes 🛑
- Adjusted embeded configuration to support logs/metrics and traces by default.
- Added support for resource catalog.
- Replaced Custom plaintext Configuration mechanism with Parameter Store as CF template parameters can only be 4096 bypes which was insufficient for many custom configurations.
- Added AP3 Region.

### 0.0.15 / 2024-12-19
- Removed the line from Opentelemetry config which caused the agent to fail

### 0.0.14 / 2024-08-28
- Adjusted how ENV variables are set in the ECS-EC2 embedded otel config,`$VAR` has been deprecated in favor of `${VAR}`
- Updated README to reflect that as of `v0.3.0` decoding base64 encoded env variables is not supported.
- Added `account-` prefix to account ID default subsystem name in embedded otel config to fix issue with this value being interpreted as a float during unmarshalling in otel.

### 0.0.14 / 2024-06-09
- Added config flag to ecs-ec2 task definition

### 0.0.13 / 2024-05-21
- Update US2 URL

### 0.0.12 / 2024-05-16
- Added validation using operator route to default otel config for ecs-ec2 config

### 0.0.11 / 2024-04-05
- Remove deprecated PrivateKey Param from ecs-ec2 otel deployment

### 0.0.10 / 2024-03-21
- [cds-1099] set default force_flush_period parameter to 0 for ecs-ec2 otel filelog receiver


### 0.0.9 / 2024-03-15
- [cds-1099] add recombine operator to default configuration for opentelemetry ecs-ec2 integration
- reverted previous fix for ECS EC2 default Otel configuration filelog receiver include statement to match the new mount scope

### 0.0.8 / 2024-03-13
- Fixed ECS EC2 default Otel configuration filelog receiver include statement to match the new mount scope
- Fixed ECS EC2 otel mount point config for hostfs

### 0.0.7 / 2024-02-23
- Updated ECS EC2 default Otel configuration to log level warn.

### 0.0.6 / 2024-02-13
- [update],[otel]: Restrict mount vol scope; enable metrics otlp; enable batch with defaults. Soft-deprecate previous cx region codes for replacements; Hard-deprecate param name `PrivateKey` for `CoralogixApiKey`; Readme content sync with terraform version, formatting.

### 0.0.5 / 2024-01-15
- Added pprof extension to default ecs-ec2 otel configuration

### 0.0.5 / 2023-10-25
* Added Healthcheck to default ecs-ec2 configuration
* Remove default image for otel ecs-ec2 template


### 0.0.5 / 2023-10-23
* Updated default ecs-ec2 default templates 
    - removed  unnecessary OTEL_RESOURCE_ATTRIBUTES from default configuration  
    - updated default `ecsattributes` config to include `docker.name`
    - added resourcedetection for otel-collector metrics
    - removed unnecssary differences between default and metric configurations


### 0.0.4 / 2023-10-04
* Removed ecsattributes filters from default configuration

### 0.0.3 / 2023-09-29
* Add Otel Collector metrics to default configuration embedded in template.

### 0.0.2 / 2023-09-20
* Update cdot image description to advise users that a tag must be selected, latest is not supported

### 0.0.2 / 2023-09-11
* Added EC2 ECS Windows Example for metrics collection

### 0.0.1 / 2023--08-02
* Updated Otel ECS-EC2 cloudformation template. Added embedded support for logs, metrics and traces
* Updated the default Otel container image used to coralogixrepo/coralogix-otel-collector

### 0.0.2 / 2023-08-16
* Updated Otel ECS-EC2 to support US2 region.

### 0.0.2 / 2023-10-17
* Removed log.file.path from coralogix exporter subsystem_name_attributes, too many permutations.
