#### Operators

* [Like](#like)
* [Not Like](#not-like)

## Like

A operator that compares strings.

#### Syntax

```php
public function like(string $column, string $value): self;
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

The opposite of `LIKE`.

#### Syntax

```php
public function notLike(string $column, string $value): self;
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

---
[🡄 Is Between Or Not](is-between-or-not) | [Is Greater Than Equal To 🡆](is-greater-than-equal-to)

