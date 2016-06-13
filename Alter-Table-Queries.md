Used Classes:

```php
use SQLBuilder\Universal\Query\CreateTableQuery;
use SQLBuilder\Universal\Query\DropTableQuery;
use SQLBuilder\Universal\Query\AlterTableQuery;
```


### Drop Column By Name

```php
$q = new AlterTableQuery('products');
$q->dropColumnByName('name');
```

### Rename Column (pgsql only)

```php
$q = new AlterTableQuery('products');
$q->renameColumn(new Column('name'), new Column('title', 'varchar(30)'));
```

### Modify Column

```php
// Column type is required for MySQL to modify
$column = new Column('name', 'text');
$column->null();

$q = new AlterTableQuery('products');
$q->modifyColumn($column);
```