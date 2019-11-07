#### Syntax

```php
function where(Closure $conditions): ConditionInterface;
function and(Closure $conditions): ConditionInterface;
function or(Closure $conditions): ConditionInterface;
```

#### Example

PHP's way:

```php
$repository
    ->where(function ($repository) {
        return $repository->gte('age', 18)
           ->isNull('canceled_at');
    })
    ->or(function ($repository) {
        return $repository->lte('size', 100)
           ->equals('active', 1);
    })
    ->and(function ($repository) {
        return $repository->between('birth_date', '1980-01-01', '1999-12-31');
    });
```

SQL's representation:

```sql
WHERE (age >= 18 AND canceled_at IS NULL) OR (size <= 100 AND active = 1) 
  AND (birth_date BETWEEN '1980-01-01' AND '1999-12-31');
```