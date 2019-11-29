This method starts at index defined of query's result.

#### Syntax

```php
public function offset(int $startsAt): ShowInterface;
```

#### Example 

PHP's way:

```php
$repository->offset(50);
```

SQL's Representation:

```sql
OFFSET 50
```

---
[🡄 Limit](limit) | [Eager Loading 🡆](eager-loading)