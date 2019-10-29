#### Is Equal To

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
WHERE product_id = 123
```

#### Example 2

PHP's way:

```php
$repository->isEqualTo('user_id', [1, 2, 3]);
```

SQL's Representation:

```sql
WHERE user_id IN (1, 2, 3)
```

#### Example 3

PHP's way:

```php
$repository->equals('email', 'joedoe@gmail.com')
    ->orEquals('email', 'test@test.com');
```

SQL's Representation:

```sql
WHERE email = 'joedoe@gmail.com' OR email = 'test@test.com'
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