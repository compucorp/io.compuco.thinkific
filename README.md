## io.compuco.thinkific

This extension integrates Thinkific LMS with civicrm.

The extension is licensed under [AGPL-3.0](LICENSE.txt).

## Requirements

* PHP v8.1+
* CiviCRM 5.75 or later

## Installation (Web UI)

Learn more about installing CiviCRM extensions in the [CiviCRM Sysadmin Guide](https://docs.civicrm.org/sysadmin/en/latest/customize/extensions/).

## Installation (CLI, Zip)

Sysadmins and developers may download the `.zip` file for this extension and
install it with the command-line tool [cv](https://github.com/civicrm/cv).

```bash
cd <extension-dir>
cv dl io.compuco.thinkific@https://github.com/compucorp/io.compuco.thinkific/archive/master.zip
```

## Running the tests

CI runs the PHPUnit tests with PHPUnit 9 on CiviCRM 6.4.1 and PHP 8.3 (the
`compucorp/php-fpm.civicrm:8.3` image), and runs phpstan against the same
build. See `.github/workflows/`.

To run them locally, enable the extension on a CiviCRM site built with
buildkit, point `TEST_DB_DSN` at an empty test database in
`civicrm.settings.php`, then from the extension directory run:

```bash
phpunit9
./bin/phpstan.phar analyse -c phpstan.neon
```
