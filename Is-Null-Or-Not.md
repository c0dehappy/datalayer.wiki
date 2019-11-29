#### Operators

* [Is Null](#is-null)
* [Is Not Null](#is-not-null)

## Is Null

A operator that represents the field's value is null.

#### Syntax

```php
public function isNull(string $column): ConditionInterface;
```

#### Alias

```php
public function null(string $column): ConditionInterface;
```

#### Example 1

PHP's way:

```php
$repository->isNull('deleted_at');
```

SQL's Representation:

```sql
WHERE deleted_at IS NULL;
```

#### Example 2

PHP's way:

```php
$repository->null('canceled_at');
```

SQL's Representation:

```sql
WHERE canceled_at IS NULL;
```

#### Example 3

PHP's way:

```php
$repository->isNull('email')
    ->orIsNull('status');
```

SQL's Representation:

```sql
WHERE email IS NULL OR status IS NULL;
```

#### Example 4

PHP's way:

```php
$repository->null('created_at')
    ->orNull('user_id');
```

SQL's Representation:

```sql
WHERE created_at IS NULL OR user_id IS NULL;
```

## Is Not Null

A operator that represents field's value is not null.

#### Syntax

```php
public function isNotNull(string $column): ConditionInterface;
```

#### Alias

```php
public function notNull(string $column): ConditionInterface;
```

#### Example 1

PHP's way:

```php
$repository->isNotNull('name');
```

SQL's Representation:

```sql
WHERE name IS NOT NULL;
```

#### Example 2

PHP's way:

```php
$repository->notNull('paid_at');
```

SQL's Representation:

```sql
WHERE paid_at IS NOT NULL;
```

#### Example 3

PHP's way:

```php
$repository->isNotNull('delivery_at')
    ->orIsNotNull('email');
```

SQL's Representation:

```sql
WHERE delivery_at IS NOT NULL OR email IS NOT NULL;
```

#### Example 4

PHP's way:

```php
$repository->notNull('address')
    ->orNotNull('city');
```

SQL's Representation:

```sql
WHERE address IS NOT NULL OR city IS NOT NULL;
```

---
[🡄 Is Less Than Equal To](is-less-than-equal-to) | [Grouped Conditions 🡆](grouped-conditions)