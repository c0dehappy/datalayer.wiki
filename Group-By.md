## Group By

This method agroups rows to summarize.

#### Syntax

```php
public function groupBy(string $column1, string $column2, ...): self;
public function groupBy(array $columns): self;
public function groupBy(string $sql): self;
```

#### Example 1

PHP's way:

```php
$repository->groupBy('user_id', 1);
```

SQL's Representation:

```sql
GROUP BY
  user_id, 1
```

#### Example 2

PHP's way:

```php
$repository->groupBy([
    'brand_id',
    'category_id',
]);
```

SQL's Representation:

```sql
GROUP BY
  brand_id, category_id
```

#### Example 3

PHP's way:

```php
$repository->groupBy('customer_id, CAST(created_at AS DATE)');
```

SQL's Representation:

```sql
GROUP BY
  customer_id, CAST(created_at AS DATE)
```

---
[🡄 Grouped Conditions](grouped-conditions) | [Having 🡆](having)