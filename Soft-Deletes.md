Avaliable for classes that extends `CodeHappy\DataLayer\Repository`.

#### Usage

```php
<?php

namespace App\Repositories;

use CodeHappy\DataLayer\Repository;
use CodeHappy\DataLayer\Traits\SoftDeletes;

class UserRepository extends Repository
{
    use SoftDeletes;
}
```

#### Methods

The same found in the [Laravel Documentation](https://laravel.com/docs/master/eloquent#querying-soft-deleted-models).

* [With Trashed](#with-trashed)
* [Only Trashed](#only-trashed)
* [Restore From Trash](#restore-from-trash)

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

## Only Trashed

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

## Restore From Trash

Restore the trashed records.

#### Syntax

```php
public function restoreFromTrash(): bool|null
```

#### Example

```php
$restored = $repository
    ->onlyTrashed()
    ->restoreFromTrash();

if ($restored === null) {
    echo 'No registers found';
} elseif ($restored === true) {
    echo 'Registers recovered';
}
```

---
[🡄 Cacheable](cacheable) | [Exit 🡆](https://github.com/c0dehappy/datalayer)