The same as found in the [Laravel Documentations](https://laravel.com/docs/master/eloquent-relationships#eager-loading).

## With

#### Syntax

```php
public function with(string $relation1, string $relation2, ...): SortInterface;
public function with(array $relations): SortInterface;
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
```

#### Example 3

Nested relationships:

```php
$repository->with('author.contacts');
```
