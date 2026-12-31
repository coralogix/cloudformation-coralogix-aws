# Changelog

## sf-eventlog
### 1.1.1 / 31.12.2026

* [Update] The function runs on Python 3.14. AWS has deprecated Python 3.9.
* [Update] Logs go to the current Coralogix ingestion endpoint. `CoralogixRegion` takes `EU1` to `US3`, and the old region names still work.
* [Update] New optional `SnsKmsKeyArn` parameter encrypts the failure notification topic.
* [Bug fix] The `arm64` option no longer depends on an x86_64-only library.

### 1.0.3

* [Bug fix] fix sf update in api.
<!-- To add a new entry write: -->
<!-- ### version / full date -->
<!-- * [Update/Bug fix] message that describes the changes that you apply -->