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

CI runs the PHPUnit tests with PHPUnit 9, and phpstan in a separate job, on
CiviCRM 6.4.1 with the Compuco 6.4.1 core patches, PHP 8.3 (the
`compucorp/php-fpm.civicrm:8.3` image) and MySQL 8.0. See
`.github/workflows/`.

To run them locally, use a buildkit site with the extension enabled and
checked out at `<civicrm>/tools/extensions/thinkific`, as in CI:
`phpstan.neon` finds CiviCRM through `../../../`. Create an empty test
database and add its DSN at the top of `civicrm.settings.php`:

```php
$GLOBALS['_CV']['TEST_DB_DSN'] = 'mysql://user:pass@host:3306/civicrm_test?new_link=true';
```

Then, from the extension directory:

```bash
phpunit9
./bin/phpstan.phar analyse -c phpstan.neon
```
