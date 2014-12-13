### Installation

To use SQLBuilder, you can require the package in your composer.json file:

```json
{
    "require": {
        "corneltek/sqlbuilder": "2~"
    }
}
```

And then, you can run the command below if you're in the development environment:

```
composer install --dev --prefer-source
```

For production environment you can run:

```
composer install --optimize-autoloader
```

### Defining Driver Object

SQLBuilder detect the database platform (mysql, pgsql, sqlite) by checking the driver class instance you pass to it. There are 3 pre-defined driver classes:

- SQLBuilder\Driver\MySQLDriver
- SQLBuilder\Driver\PgSQLDriver
- SQLBuilder\Driver\SQLiteDriver

The internal implementation is using the code below to check the driver type, hence it's faster than comparing string:

```php
if ($driver instanceof MySQLDriver) {
   // .. do something with MySQL
}
```

To initialize a driver object is easy:

```php
use SQLBuilder\Driver\MySQLDriver;
$driver = new MySQLDriver;
```

And you're done.

### Setting up string quote handler

To quote strings into SQL queries, you can specify the quote handler to your driver object, for example, PDO::quote method:

```php
$driver->setQuoter(array($pdo, 'quote'));
```

But if you're binding your string value with parameter marker, you don't actually need it. we will describe how to bind a value the later section.







