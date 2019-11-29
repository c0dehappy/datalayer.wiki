This method sorts the result.

#### Syntax

```php
public function orderBy(string $column, string $orientation): SortInterface;
public function orderBy(string $column1, string $column2, ...): SortInterface;
public function orderBy(array $columns): SortInterface;
public function orderBy(string $sql): SortInterface;
```

#### Example 1

PHP's way:

```php
$repository->orderBy('user_id');
```

SQL's Representation:

```sql
ORDER BY user_id
```

#### Example 2

PHP's way:

```php
$repository->orderBy('name', 'DESC');
```

SQL's Representation:

```sql
ORDER BY
  name DESC
```

#### Example 3

PHP's way:

```php
$repository->orderBy('customer_id' , 'CAST(created_at AS DATE) DESC');
```

SQL's Representation:

```sql
ORDER BY
  customer_id, CAST(created_at AS DATE) DESC
```

#### Example 4

PHP's way:

```php
$repository->orderBy([
   'id' => 'DESC',
   'email',
]);
```

SQL's Representation:

```sql
ORDER BY
  id DESC, email
```

#### Example 5

PHP's way:

```php
$repository->orderBy([
   'id' => 'DESC',
   'email' => 'ASC',
]);
```

SQL's Representation:

```sql
ORDER BY
  id DESC, email ASC
```

#### Example 6

PHP's way:

```php
$repository->orderBy('name, id DESC, locked_at');
```

SQL's Representation:

```sql
ORDER BY
  name, id DESC, locked_at
```

---
[🡄 Having](having) | [Sorting 🡆](order-by)