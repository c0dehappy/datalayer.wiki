## Select

This method defines the columns to display.

#### Syntax

```php
public function select(string $column1, string $column2, ...): self;
public function select([string $column1, string $column2, ...]): self;
public function select(string $sql): self;
```

#### Example 1

PHP's way:

```php
$repository->select('*');
```

SQL's Representation:

```sql
SELECT *
```

#### Example 2

PHP's way:

```php
$repository->select('id', 'name', 'email', 'created_at');
```

SQL's Representation:

```sql
SELECT id, name, email, created_at
```

#### Example 3

PHP's way:

```php
$repository->select(['id', 'name', 'email', 'created_at']);
```

SQL's Representation:

```sql
SELECT id, name, email, created_at
```

#### Example 4

PHP's way:

```php
$repository->select('orders.id', 'customers.name', 'orders.date');
```

SQL's Representation:

```sql
SELECT orders.id, customers.name, orders.date
```

#### Example 5

PHP's way:

```php
$repository->select('orders.customer_id, SUM(orders.total) AS total_order');
```

SQL's Representation:

```sql
SELECT orders.customer_id, SUM(orders.total) AS total_order
```

---
<p style="text-align: center;">[🡄 Delete](delete) | [Inner Join 🡆](inner-join)</p>
