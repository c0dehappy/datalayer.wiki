#### Methods

The same found in the [Laravel Documentation](https://laravel.com/docs/master/eloquent#querying-soft-deleted-models).

* [With Trashed](#with-trashed)
* [Only Trashed](#only-trashed)
* [Restore](#restore)

## With Trashed

Retrieve all records, including records from the trash.

#### Syntax

```php
public function withTrashed(): self;
```

#### Example

```php
$allRecords = $repository
    ->withTrashed()
    ->fetch();
```

## Onyly Trashed

Retrieve only the records from trash.

#### Syntax

```php
public function onlyTrashed(): self;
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

#### Syntax

```php
public function restore(): self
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