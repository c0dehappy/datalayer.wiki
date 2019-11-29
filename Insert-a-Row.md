This method creates a new entry.

#### Syntax

```php
public function create(array $data): Model;
```

#### Example

```php
$instance = $repository->create([
    'name' => 'Joe Doe',
    'email' => 'joe@doe.com',
]);

echo 'User #' . $user->id . ' created';
```

---
[🡄 Basic Usage](basic-usage) | [Update a Row 🡆](update-a-row)
