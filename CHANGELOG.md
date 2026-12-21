CHANGELOG
=========
21 December 2026 - Version 13.6.5
------------------------------
- Removed the pin on `masterminds/html5` because `drupal/core-recommended` 10.6.24 requires `~2.13.0`.

15 December 2026 - Version 13.6.4
------------------------------
- Added compatibility with `masterminds/html5 2.12.0` (Drupal core issue: https://www.drupal.org/project/drupal/issues/3633064).

10 December 2026 - Version 13.6.3
------------------------------
- Clarified the two-pass install process in the README.
- Removed simpleSAMLphp from Openfed in favor of project-specific implementations.
- Bumped PHP platform requirement to 8.3.

25 February 2026 - Version 13.6.2
------------------------------
- The composer-merge-plugin package version is now limited.

09 February 2026 - Version 13.6.1
------------------------------
- The "openfed-upgrade" script is now also included to facilitate major Openfed upgrades.
- The _sass-framework library can now be required via Composer for custom themes.
- Reordered the merge-plugin includes to ensure compatibility with ckeditor_codemirror, which requires version 5.6.21.
