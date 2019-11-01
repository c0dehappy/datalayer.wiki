## Grouped Conditions

#### Syntax

```php
function and(Closure $conditions): ConditionInterface;
function or(Closure $conditions): ConditionInterface;
```

#### Example

PHP's way:

```php
$repository
    ->and(function ($repository) {
        return $repository->gte('age', 18)
           ->isNull('canceled_at');
    })
    ->or(function ($repository) {
        return $repository->lte('size', 100)
           ->equals('active', 1);
    });
```

SQL's representation:

```sql
WHERE (age >= 18 AND canceled_at IS NULL) OR (size <= 100 AND active = 1);
```