## Where Raw

If you want to write the SQL clausule. Free to make conditions.

#### Syntax

```php
public function where(string $sql): ConditionInterface;
```

#### Example

PHP's way:

```php
$repository->where("user_id IS NULL OR name LIKE 'Mary%'");
```

SQL's Representation:

```sql
WHERE user IS NULL OR name LIKE 'Mary%';
```