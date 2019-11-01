#### Operations

* [Update](#Update)
* [Delete](#Delete)

It's possible to make a query and execute the commands above.

## Update

#### Syntax

```sql
public function update(array $data): int
```

This method returns the number of rows affected.

#### Example

PHP's way:

```php
$repository
    ->isBetween('price', 0.99, 1.99)
    ->update([
        'category_id' => 22,  
    ]);
```

SQL's representation:

```sql
UPDATE products SET category_id = 22 WHERE price BETWEEN 0.99 AND 1.99;
```

## Delete

#### Syntax

```sql
public function delete(): int
```

This method returns the number of rows affected.

#### Example

```php
$repository
    ->equals('active', 0)
    ->delete();
```

SQL's representation:

```sql
DELETE FROM users WHERE active = 0;
```