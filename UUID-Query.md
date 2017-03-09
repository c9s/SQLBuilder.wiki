SQLBuilder package provides an universal query class for querying UUID() on different platforms:

```php
use SQLBuilder\Universal\UUIDQuery;
$query = new UUIDQuery;
$sql = $query->toSql($driver, $args);
```