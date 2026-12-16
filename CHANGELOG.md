5.4.0-SNAPSHOT (WIP)
==================

Bug fixes:
* [OLMIS-8492](https://openlmis.atlassian.net/browse/OLMIS-8492): Reports encode the selected filter values in the URL. A value with `[` or `]` failed with HTTP 400, and one with `&`, `+` or `#` was cut or changed.

5.3.0 / 2026-09-29
==================
New functionality:
* [MW-1449](https://openlmis.atlassian.net/browse/MW-1449): Replaced the Superset OAuth iframe with the Superset Embedded SDK for Superset reports that have an Embedded UUID configured. The legacy OAuth iframe path is preserved as a fallback when no Embedded UUID is set.

Improvements:
* SonarCloud now receives JS unit-test coverage (lcov) so the quality gate reflects real coverage on new code.
* Feed sonar.projectVersion from project.properties so SonarCloud's New Code baseline tracks releases.
* [ODRC-24](https://openlmis.atlassian.net/browse/ODRC-24) Attach language parameter to report request

Bug fixes:
* [OLMIS-8294](https://openlmis.atlassian.net/browse/OLMIS-8294): Pass sonar.projectVersion to the SonarCloud scanner through its args instead of appending it to sonar-project.properties during the build, so a missing trailing newline can no longer glue it onto the lcov report-path line and drop coverage to 0%.


5.2.15 / 2025-11-27
==================

5.2.14 / 2025-03-31
==================

Bug fixes:
* [OLMIS-8099](https://openlmis.atlassian.net/browse/OLMIS-8099): Changed report url only for Superset reports, added requisitions reporting_service

5.2.13 / 2025-01-13
==================

Improvements:
* [SELV3-783](https://openlmis.atlassian.net/browse/SELV3-783): Fetching dashboard reports from backend, displaying reports by their categories

5.2.12 / 2024-10-31
==================

5.2.11 / 2023-11-07
==================

5.2.10 / 2023-06-26
==================
Bug fixes:
* [OLMIS-7772](https://openlmis.atlassian.net/browse/OLMIS-7772): Fix issues with new Chrome popover functionality

5.2.9 / 2023-04-05
==================

5.2.7 / 2021-10-28
==================

Improvements:
* [OLMIS-7314](https://openlmis.atlassian.net/browse/OLMIS-7314): Update scss files to enable webpack build.

5.2.6 / 2021-05-27
==================

Improvements:
* Updated dev-ui version to 9.0.2.
* Updated ui-components version to 7.2.5.
* Updated auth-ui version to 6.2.6.
* Updated ui-layout version to 5.1.9.
* Updated referencedata-ui version to 5.6.5.

5.2.5 / 2020-11-17
==================

Improvements:
* Updated ui-components version to 7.2.4.
* Updated auth-ui version to 6.2.5.
* Updated referencedata-ui version to 5.6.4.
* Updated ui-layout version to 5.1.8.

5.2.4 / 2020-05-12
==================

Improvements:
* Updated ui-components version to 7.2.3.
* Updated auth-ui version to 6.2.4.
* Updated referencedata-ui version to 5.6.3.
* Updated ui-layout version to 5.1.7.

5.2.3 / 2020-04-14
==================

Improvements:
* Updated ui-components version to 7.2.2.
* Updated auth-ui version to 6.2.3.
* Updated referencedata-ui version to 5.6.2.
* Updated ui-layout version to 5.1.6.

5.2.2 / 2019-12-19
==================

Improvements:
* [OLMIS-6589](https://openlmis.atlassian.net/browse/OLMIS-6589): Hide Superset's Header

5.2.1 / 2019-10-17
==================

Improvements:
* [OLMIS-6478](https://openlmis.atlassian.net/browse/OLMIS-6478): Made Superset Server URL Configurable
* [OLMIS-6504](https://openlmis.atlassian.net/browse/OLMIS-6504): Replaced OAuth Approval page for Superset by a user-friendly modal.

5.2.0 / 2019-05-27
==================

New functionality added in a backwards-compatible manner:
* [OLMIS-6055](https://openlmis.atlassian.net/browse/OLMIS-6055): Restricted displaying superset report on the list by checking rights per report.

Improvements:
* [OLMIS-6143](https://openlmis.atlassian.net/browse/OLMIS-6143): Updated Reporting Pages to reflect Superset Dashboards.

Bug fixes:
* [OLMIS-6330](https://openlmis.atlassian.net/browse/OLMIS-6330): fixed trigerring reference-ui build.

5.1.0 / 2018-12-12
==================

New functionality added in a backwards-compatible manner:
* [OLMIS-5501](https://openlmis.atlassian.net/browse/OLMIS-5501): Added superset reports

Improvements:
* [OLMIS-5409](https://openlmis.atlassian.net/browse/OLMIS-5409): Updated ui-components to version 7.0.0.
* [OLMIS-3696](https://openlmis.atlassian.net/browse/OLMIS-3696): Added dependency and development dependency locking.

5.0.6 / 2018-08-16
==================

Improvements:
* [OLMIS-4741](https://openlmis.atlassian.net/browse/OLMIS-4741): Added Jenkinsfile.
* [OLMIS-4795](https://openlmis.atlassian.net/browse/OLMIS-4795): Updated dev-ui to version 8.
* [OLMIS-4813](https://openlmis.atlassian.net/browse/OLMIS-4813): Updated ui-components to version 6.0.0.
* [OLMIS-3288](https://openlmis.atlassian.net/browse/OLMIS-3288): Fix report filters dependecy placeholder name to be flexibly named based on data from db

5.0.5 / 2018-04-24
==================

New features:
* [OLMIS-3108:](https://openlmis.atlassian.net/browse/OLMIS-3108) Updated to use dev-ui v7 transifex build process

5.0.4 / 2017-11-09
==================

Improvements:
* Updated dev-ui version to 6.

5.0.3 / 2017-09-01
==================

Big fixes:
* [OLMIS-2911](https://openlmis.atlassian.net/browse/OLMIS-2911): Added http method and body to jasper template paramter

5.0.2 / 2017-06-22
==================

Bug fixes:
* [MW-134](https://openlmis.atlassian.net/browse/MW-134): Added missing message


5.0.1 / 2017-05-26
==================

Bug fixes
* [OLMIS-2445](https://openlmis.atlassian.net/browse/OLMIS-2445) - Button and title capitalization are consistent.

5.0.0 / 2017-05-08
==================

Compatibility breaking changes:
* [OLMIS-2107](https://openlmis.atlassian.net/browse/OLMIS-2107): Add breadcrumbs to top of page navigation
  * All states have been modified to be descendants of the main state.

New functionality added in a backwards-compatible manner:
* Added support for multiple reporting services.
* Added support for predefined filter options in Jasper template parameters.
* Added support for report parameter dependencies.

Dev and tooling updates made in a backwards-compatible manner:
* [OLMIS-1609](https://openlmis.atlassian.net/browse/OLMIS-1609): UI i18N message strings are not standardized
* [OLMIS-1853](https://openlmis.atlassian.net/browse/OLMIS-1853): Separate push and pull Transifex tasks in build
  * Migrated to dev-ui v3.
* [OLMIS-2204](https://openlmis.atlassian.net/browse/OLMIS-2204): The administration menu item should always be the last menu item
  * Priority of all main navigation states have been changed to 10.
