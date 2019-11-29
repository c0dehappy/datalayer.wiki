#### Methods

The same found in the [Laravel Documentation](https://laravel.com/docs/master/eloquent#querying-soft-deleted-models).

* [With Trashed](#with-trashed)
* [Only Trashed](#only-trashed)
* [Restore](#restore)

## With Trashed

Retrieve all records, including records from the trash.

#### Sintax

```php
public function withTrashed(): SoftDeleteInterface;
```

#### Example

```php
$allRecords = $repository
    ->withTrashed()
    ->fetch();
```

## Onyly Trashed

Retrieve only the records from trash.

#### Sintax

```php
public function onlyTrashed(): SoftDeleteInterface;
```

#### Example

```php
$allRecords = $repository
    ->onlyTrashed()
    ->where('id < 1000')
    ->fetch();
```

## Restore

Restore the trashed records.

#### Sintax

```php
public function restore(): int
```

#### Example

```php
$restored = $repository
    ->onlyTrashed()
    ->restore();

echo $restored . ' records restored';
```

---
[🡄 Eager Loading](eager-loading) | [Outputs 🡆](outputs)