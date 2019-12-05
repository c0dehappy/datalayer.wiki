This method defines a relationship to another table in your query.

#### Syntax

```php
public function rightJoin(string $table, string|array|Closure $relations): self;
public function rightJoin(string $table, string $column1, string $column2): self;
```

#### Alias

```php
public function rjoin(string $table, string|array|Closure $relations): self;
public function rjoin(string $table, string $column1, string $column2): self;
```

#### Example 1

PHP's way:

```php
$repository->rightJoin('users', 'users.id = orders.user_id');
```

SQL's Representation:

```sql
RIGHT JOIN
  users ON users.id = orders.user_id
```

#### Example 2

PHP's way:

```php
$repository->rightJoin('products', [
    'brands.id' => 'products.brand_id',
    'categories.id' => 'products.category_id',
]);
```

SQL's Representation:

```sql
RIGHT JOIN
  products ON brands.id = products.brand_id AND
  categories.id = products.category_id
```

#### Example 3

PHP's way:

```php
$repository->rightJoin('orders', function ($repository) {
    $repository->on('orders.id', '=', 'order_items.order_id');
});
```

SQL's Representation:

```sql
RIGHT JOIN
  orders ON orders.id = order_items.order_id
```

#### Example 4

PHP's way:

```php
$repository->rightJoin('providers', 'providers.id', 'services.provider_id');
```

SQL's Representation:

```sql
RIGHT JOIN
  providers ON providers.id = services.provider_id
```

---
[🡄 Left Join](left-join) | [Where 🡆](where)