#### Methods

* [Update All](#Update-All)
* [Delete All](#Delete-All)

It's possible to make a query and execute the commands above.

## Update All

#### Syntax

```sql
public function updateAll(array $data): int
```

This method returns the number of rows affected.

#### Example

PHP's way:

```php
$repository
    ->isBetween('price', 0.99, 1.99)
    ->updateAll([
        'category_id' => 22,  
    ]);
```

SQL's representation:

```sql
UPDATE products SET category_id = 22 WHERE price BETWEEN 0.99 AND 1.99;
```

## Delete All

#### Syntax

```sql
public function deleteAll(): int
```

This method returns the number of rows affected.

#### Example

```php
$repository
    ->equals('active', 0)
    ->deleteAll();
```

SQL's representation:

```sql
DELETE FROM users WHERE active = 0;
```

---
[🡄 Aggregation](aggregation) | [Advanced Queries 🡆](advanced-queries)