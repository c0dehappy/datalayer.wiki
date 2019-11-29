#### Operators

* [Is Less Than](#is-less-than)
* [Is Less Than Equal To](#is-less-than-equal-to)

## Is Less Than

A operator that represents the field's value is less than another value.

#### Syntax

```php
public function isLessThan(string $column, string|int|float $value): ConditionInterface;
```

#### Alias

```php
public function lt(string $column, string|int|float $value): ConditionInterface;
```

#### Example 1

PHP's way:

```php
$repository->isLessThan('age', 18);
```

SQL's Representation:

```sql
WHERE age < 18;
```

#### Example 2

PHP's way:

```php
$repository->lt('price', 199.99);
```

SQL's Representation:

```sql
WHERE price < 199.99;
```

#### Example 3

PHP's way:

```php
$repository->isLessThan('age', 18)
    ->orIsLessThan('birth_date', '2019-10-02');
```

SQL's Representation:

```sql
WHERE age <= 18 OR birth_date <= '2019-10-02';
```

#### Example 4

PHP's way:

```php
$repository->lt('price', 0.01)
    ->orLt('id', 999);
```

SQL's Representation:

```sql
WHERE price < 0.01 OR id < 999;
```

## Is Less Than Equal To

A operator that represents the field's value is less than equal to another value.

#### Syntax

```php
public function isLessThanEqualTo(string $column, string|int|float $value): ConditionInterface;
```

#### Alias

```php
public function lte(string $column, string|int|float $value): ConditionInterface;
```

#### Example 1

PHP's way:

```php
$repository->isLessThanEqualTo('id', 10);
```

SQL's Representation:

```sql
WHERE id <= 10;
```

#### Example 2

PHP's way:

```php
$repository->lte('size', 999);
```

SQL's Representation:

```sql
WHERE size <= 999;
```

#### Example 3

PHP's way:

```php
$repository->isLessThanEqualTo('price', 100)
    ->orIsLessThanEqualTo('quantity', 999);
```

SQL's Representation:

```sql
WHERE price <= 100 OR quantity <= 999;
```

#### Example 4

PHP's way:

```php
$repository->lte('score', 1000)
    ->orLte('age', 18);
```

SQL's Representation:

```sql
WHERE score <= 1000 OR age <= 18;
```

---
[🡄 Is Greater Than Equal To](is-greater-than-equal-to) | [Is Null Or Not 🡆](is-null-or-not)
