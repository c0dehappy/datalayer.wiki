#### Operators

* [Is Greater Than](#is-greater-than)
* [Is Greater Than Equal To](#is-greater-than-equal-to)

## Is Greater Than

A operator that represents the field's value is greater than another value.

#### Syntax

```php
public function isGreaterThan(string $column, string|int|float $value): ConditionInterface;
```

#### Alias

```php
public function gt(string $column, string|int|float $value): ConditionInterface;
```

#### Example 1

PHP's way:

```php
$repository->isGreaterThan('age', 18);
```

SQL's Representation:

```sql
WHERE age > 18;
```

#### Example 2

PHP's way:

```php
$repository->gt('price', 1.99);
```

SQL's Representation:

```sql
WHERE price > 1.99;
```

#### Example 3

PHP's way:

```php
$repository->isGreaterThan('age', 18)
    ->orIsGreaterThan('birth_date', '2019-10-02');
```

SQL's Representation:

```sql
WHERE age > 18 OR birth_date > '2019-10-02';
```

#### Example 4

PHP's way:

```php
$repository->gt('price', 0.01)
    ->orGt('id', 999);
```

SQL's Representation:

```sql
WHERE price > 0.01 OR id > 999;
```

## Is Greater Than Equal To

A operator that represents the field's value is greater than equal to another value.

#### Syntax

```php
public function isGreaterThanEqualTo(string $column, string|int|float $value): ConditionInterface;
```

#### Alias

```php
public function gte(string $column, string|int|float $value): ConditionInterface;
```

#### Example 1

PHP's way:

```php
$repository->isGreaterThanEqualTo('id', 10);
```

SQL's Representation:

```sql
WHERE id >= 10;
```

#### Example 2

PHP's way:

```php
$repository->gte('size', 999);
```

SQL's Representation:

```sql
WHERE size >= 999;
```

#### Example 3

PHP's way:

```php
$repository->isGreaterThanEqualTo('price', 100)
    ->orIsGreaterThanEqualTo('quantity', 999);
```

SQL's Representation:

```sql
WHERE price >= 100 OR quantity >= 999;
```

#### Example 4

PHP's way:

```php
$repository->gte('score', 1000)
    ->orGte('age', 18);
```

SQL's Representation:

```sql
WHERE score >= 1000 OR age >= 18;
```

---
[🡄 Like Or Not](like-or-not) | [Is Less Than Equal To 🡆](is-less-than-equal-to)
