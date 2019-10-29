#### Operators

* [Is Between](#is-between)
* [Is Not Between](#is-not-between)

## Is Between

A operator that represents a range of results.

#### Sintax

```php
public function isBetween(string $column, string|int|float $value1, string|int|float $value2): ConditionInterface;
public function isBetween(string $column, array $values): ConditionInterface;
```

#### Alias

```php
public function between(string $column, string|int|float $value1, string|int|float $value2): ConditionInterface;
public function between(string $column, string $column, array $values): ConditionInterface;
```

#### Example 1

PHP's way:

```php
$repository->isBetween('price', 1.99, 9.99);
```

SQL's Representation:

```sql
WHERE price BETWEEN 1.99 AND 9.99;
```

#### Example 2

PHP's way:

```php
$repository->isBetween('created_at', ['2019-10-02 00:00:00', '2019-10-12 23:59:59']);
```

SQL's Representation:

```sql
WHERE created_at BETWEEN '2019-10-02 00:00:00' AND '2019-10-12 23:59:59';
```

#### Example 3

PHP's way:

```php
$repository->between('age', 18, 21)
    ->orBetween('height', [5.0, 5.11]);
```

SQL's Representation:

```sql
WHERE age BETWEEN 18 AND 21 OR height BETWEEM 5.0 AND 5.11;
```

## Is Not Between

A operator that excludes a range of results.

#### Sintax

```php
public function isNotBetween(string $column, string|int|float $value1, string|int|float $value2): ConditionInterface;
public function isNotBetween(string $column, array $values): ConditionInterface;
```

#### Alias

```php
public function notBetween(string $column, string|int|float $value1, string|int|float $value2): ConditionInterface;
public function notBetween(string $column, array $values): ConditionInterface;
```

#### Example 1

PHP's way:

```php
$repository->isNotBetween('category_id', 456, 999);
```

SQL's Representation:

```sql
WHERE category_id NOT BETWEEN 456 AND 999;
```

#### Example 2

PHP's way:

```php
$repository->notBetween('user_id', [100, 200]);
```

SQL's Representation:

```sql
WHERE user_id NOT BETWEEN 100 AND 200;
```

#### Example 3

PHP's way:

```php
$repository->isNotBetween('size', 1000, 2000)
    ->orIsNotBetween('weight', 11, 22);
```

SQL's Representation:

```sql
WHERE size NOT BETWEEN 1000 AND 2000 AND weight NOT BETWEEN 11 AND 22
```

#### Example 4

PHP's way:

```php
$repository->notBetween('CAST(created_at AS DATE)', ['2010-01-01', '2010-12-31'])
    ->orNotBetween('price', 18.20, 23.45);
```

SQL's Representation:

```sql
WHERE CAST(created_at AS DATE) NOT BETWEEN '2010-01-01' AND '2010-12-31' 
OR price NOT BETWEEN 18.20 AND 23.45;
```

