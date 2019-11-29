This method deletes registry(ies).

#### Syntax

```php
public function delete(int $id1, int $id2,... ): int
public function delete(array $ids): int
```

#### Example 1

```php
$deletedRows = $repository->delete(1234);

if ($deletedRows === 0) {
    echo 'Not found'; 
} else {
    echo 'User #1234 deleted';
}
```

#### Example 2

```php
$deletedRows = $repository->delete(1, 2, 3);

if ($deletedRows === 0) {
    echo 'Not found'; 
} else {
    echo $deletedRows . ' row(s) deleted';
}
```
#### Example 3

```php
$deletedRows = $repository->delete([1, 2, 3]);

if ($deletedRows === 0) {
    echo 'Not found'; 
} else {
    echo $deletedRows . ' row(s) deleted';
}
```
---
[🡄 Update a Row](update-a-row) | [Select Columns 🡆](select-columns)


