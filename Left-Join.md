This method defines a conditional relationship to another table in your query.

#### Syntax

```php
public function leftJoin(string $table, string|array|Closure $relations): self;
```

#### Alias

```php
public function ljoin(string $table, string|array|Closure $relations): self;
```

#### Example 1

PHP's way:

```php
$repository->leftJoin('users', 'users.id = orders.user_id');
```

SQL's Representation:

```sql
LEFT JOIN
  users ON users.id = orders.user_id
```

#### Example 2

PHP's way:

```php
$repository->leftJoin('products', [
    'brands.id' => 'products.brand_id',
    'categories.id' => 'products.category_id',
]);
```

SQL's Representation:

```sql
LEFT JOIN
  products ON brands.id = products.brand_id AND
  categories.id = products.category_id
```

#### Example 3

PHP's way:

```php
$repository->leftJoin('orders', function ($repository) {
    $repository->on('orders.id', '=', 'order_items.order_id');
});
```

SQL's Representation:

```sql
LEFT JOIN
  orders ON orders.id = order_items.order_id
```

---
[🡄 Inner Join](inner-join) | [Right Join 🡆](right-join)