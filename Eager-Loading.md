The same as found in the [Laravel Documentations](https://laravel.com/docs/master/eloquent-relationships#eager-loading).

## With

#### Syntax

```php
public function with(string $relation1, string $relation2, ...): self;
public function with(array|string $relations): self;
```

#### Example 1

Simple relationship:

```php
$repository->with('users');
```

#### Example 2

Multiple relationships:

```php
$repository->with('users', 'stores');

// or

$repository->with(['products', 'categories', 'brands']);

// or

$repository->with('users,companies,customers');
```

#### Example 3

Nested relationships:

```php
$repository->with('author.contacts');
```

---
[🡄 Offset](offset) | [Soft Deletes 🡆](soft-deletes)