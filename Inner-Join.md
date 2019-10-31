## Inner Join

This method defines an existent relationship to another table in your query.

#### Sintax

```php
public function innerJoin(string $table, string|array|Closure $relations): JoinInterface;
public function innerJoin(string $table, string $column1, string $column2): JoinInterface;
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