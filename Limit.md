This method takes only the quantity passed.

#### Syntax

```php
public function limit(int $max): self;
```

#### Example 

PHP's way:

```php
$repository->limit(100);
```

SQL's Representation:

```sql
LIMIT 100
```

---
[🡄 Sorting](order-by) | [Offset 🡆](offset)