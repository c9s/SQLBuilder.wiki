`SQLBuilder\SyntaxExtender` let you register a customized method name to a syntax class:

Basically it passes the method arguments to the constructor of the syntax class that is registered to the query object.

You can add the code below to support syntax extender:

```php
class FooQuery {
  use SQLBuilder\SyntaxExtender;
  public function __call($methodName, $arguments = array()) {
    return $this->someProperty = $this->handleSyntax($methodName, $arguments);
  }
}
```

And here is the usage:

```php
$q = new AlterTableQuery('products');
$q->registerClass('setEngine', 'SQLBuilder\MySQL\Syntax\AlterTableSetEngine');
$q->setEngine('InnoDB');

$this->assertSqlStrings($q, [ 
    [new MySQLDriver, 'ALTER TABLE `products` ENGINE = \'InnoDB\''],
]);
```
