## Inner Join

This method defines an existent relationship to another table in your query.

#### Syntax

```php
public function innerJoin(string $table, string|array|Closure $relations): self;
public function innerJoin(string $table, string $column1, string $column2): self;
```
#### Alias

```php
public function join(string $table, string|array|Closure $relations): self;
public function join(string $table, string $column1, string $column2): self;
```

#### Example 1

PHP's way:

```php
$repository->innerJoin('users', 'users.id = orders.user_id');
```

SQL's Representation:

```sql
INNER JOIN
  users ON users.id = orders.user_id
```

#### Example 2

PHP's way:

```php
$repository->innerJoin('products', [
    'brands.id' => 'products.brand_id',
    'categories.id' => 'products.category_id',
]);
```

SQL's Representation:

```sql
INNER JOIN
  products ON brands.id = products.brand_id AND
  categories.id = products.category_id
```

#### Example 3

PHP's way:

```php
$repository->innerJoin('orders', function ($repository) {
    $repository->on('orders.id', '=', 'order_items.order_id');
});
```

SQL's Representation:

```sql
INNER JOIN
  orders ON orders.id = order_items.order_id
```

#### Example 4

PHP's way:

```php
$repository->innerJoin('providers', 'providers.id', 'services.provider_id');
```

SQL's Representation:

```sql
INNER JOIN
  providers ON providers.id = services.provider_id
```

---
[🡄 Select Columns](select-columns) | [Left Join 🡆](left-join)