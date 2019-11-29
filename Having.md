## Having

This method agroups rows to summarize.

#### Sintax

```php
public function having(string $column, string $comparator, string|int|bool|float $value): SummaryInterface;
public function having(string $sql): SummaryInterface;
```

#### Example 1

PHP's way:

```php
$repository->having('COUNT(id)', '>', 1);
```

SQL's Representation:

```sql
HAVING
  COUNT(id) > 1
```

#### Example 2

PHP's way:

```php
$repository->having('SUM(quantity) > 1000');
```

SQL's Representation:

```sql
HAVING
  SUM(quantity) > 1000
```

---
[🡄 Group By](group-by) | [Sorting 🡆](order-by)

