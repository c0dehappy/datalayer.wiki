#### Operators

* [Greater Than](#is-greater-than)
* [Greater Than Equal To](#is-greater-than-equal-to)

## Greater Than

A operator that represents the field's value greater than.

#### Sintax

```php
public function equals(string $column, string|array|int|bool|float $value): ConditionInterface;
```

#### Alias

```php
public function isEqualTo(string $column, string|array|int|bool|float $value): ConditionInterface;
```

#### Example 1

PHP's way:

```php
$repository->equals('product_id', 123);
```

SQL's Representation:

```sql
WHERE product_id = 123;
```

#### Example 2

PHP's way:

```php
$repository->isEqualTo('user_id', [1, 2, 3]);
```

SQL's Representation:

```sql
WHERE user_id IN (1, 2, 3);
```

#### Example 3

PHP's way:

```php
$repository->equals('email', 'joedoe@gmail.com')
    ->orEquals('email', 'test@test.com');
```

SQL's Representation:

```sql
WHERE email = 'joedoe@gmail.com' OR email = 'test@test.com';
```

#### Example 4

PHP's way:

```php
$repository->isEqualTo('email', ['joedoe@gmail.com', 'test@test.com'])
    ->orIsEqualTo('age', 18);
```

SQL's Representation:

```sql
WHERE email IN ('joedoe@gmail.com', 'test@test.com') OR age = 18;
```

## Is Not Equal To

A operator that represents difference.

#### Sintax

```php
public function notEquals(string $column, string|array|int|bool|float $value): ConditionInterface;
```

#### Alias

```php
public function isNotEqualTo(string $column, string|array|int|bool|float $value): ConditionInterface;
```

#### Example 1

PHP's way:

```php
$repository->notEquals('category_id', 456);
```

SQL's Representation:

```sql
WHERE category_id <> 456;
```

#### Example 2

PHP's way:

```php
$repository->isNotEqualTo('user_id', [1, 2, 3]);
```

SQL's Representation:

```sql
WHERE user_id NOT IN (1, 2, 3);
```

#### Example 3

PHP's way:

```php
$repository->notEquals('email', 'joedoe@gmail.com')
    ->notEquals('email', 'test@test.com');
```

SQL's Representation:

```sql
WHERE email <> 'joedoe@gmail.com' AND email <> 'test@test.com';
```

#### Example 4

PHP's way:

```php
$repository->isNotEqualsTo('email', ['joedoe@gmail.com', 'test@test.com'])
    ->orIsNotEqualTo('age', 18);
```

SQL's Representation:

```sql
WHERE email NOT IN ('joedoe@gmail.com', 'test@test.com') OR age <> 18;
```

