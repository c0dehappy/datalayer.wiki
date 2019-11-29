This method updates data from registry by ID.

#### Syntax

```php
public function update(array $data, int $id): Model|bool;
```

#### Example

```php
$instance = $repository->update([
    'email' => 'joe.doe@gmail.com',
], 1);

if ($instance === false) {
    echo 'User #1 not found'; 
} else {
    echo 'Data updated with new email ' . $instance->email;
}
```

---
[🡄 Insert a Row](insert-a-row) | [Delete By IDs 🡆](delete-by-ids)


