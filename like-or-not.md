#### Operators

* [Like](#like)
* [Not Like](#not-like)

## Like

A operator that compares strings.

#### Sintax

```php
public function like(string $column, string $value): ConditionInterface;
```

#### Example 1

PHP's way:

```php
$repository->like('name', 'Joe Doe');
```

SQL's Representation:

```sql
WHERE name LIKE 'Joe Doe';
```

#### Example 2

PHP's way:

```php
$repository->like('name', 'Joe%');
```

SQL's Representation:

```sql
WHERE name LIKE 'Joe%';
```

#### Example 3

PHP's way:

```php
$repository->like('name', '%Doe');
```

SQL's Representation:

```sql
WHERE name LIKE '%Doe';
```

#### Example 4

PHP's way:

```php
$repository->like('name', '%oe%');
```

SQL's Representation:

```sql
WHERE name LIKE '%oe%';
```

## Not Like

A operator that represents difference.

#### Sintax

```php
public function notLike(string $column, string $value): ConditionInterface;
```

#### Example 1

PHP's way:

```php
$repository->notLike('name', 'Joe Doe');
```

SQL's Representation:

```sql
WHERE name LIKE 'Joe Doe';
```

#### Example 2

PHP's way:

```php
$repository->notLike('name', 'Joe%');
```

SQL's Representation:

```sql
WHERE name NOT LIKE 'Joe%';
```

#### Example 3

PHP's way:

```php
$repository->notLike('name', '%Doe');
```

SQL's Representation:

```sql
WHERE name NOT LIKE '%Doe';
```

#### Example 4

PHP's way:

```php
$repository->notLike('name', '%oe%');
```

SQL's Representation:

```sql
WHERE name NOT LIKE '%oe%';
```

