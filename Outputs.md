#### Outputs

* [Fetch By ID](#Fetch-By-ID)
* [Fetch](#Fetch)
* [Fetch All](#Fetch-All)
* [Fetch First](#Fetch-First)
* [Paginate](#Paginate)
* [Distinct](#distinct)

## Fetch By ID

Find a register by ID.

#### Syntax

```php
public function fetchById(int $resourceId): Model|null
```

#### Example

```php
$user = $repository->fetchById(1);

if ($user === null) {
    echo 'User #1 not found';
} else {
    echo $user->name . ' <' . $user->email . '>';
}
```

## Fetch All

#### Syntax

```php
public function fetch(): Collection
```

#### Example

```php
$users = $repository
     ->isEqualTo('active', 1)
     ->fetch();
if ($users->isEmpty() === true) {
    echo 'Users not found';
} else {
    foreach ($users as $user) {
        echo $user->name . ' <' . $user->email . '>' . PHP_EOL;
    }
}
```

## Fetch All

#### Syntax

```php
public function fetchAll(): Collection
```

#### Example

```php
$statuses = $repository
     ->fetchAll();
if ($statuses->isEmpty() === true) {
    echo 'Statuses not found';
} else {
    foreach ($statuses as $status) {
        echo $status->name . PHP_EOL;
    }
}
```

## Fetch First

#### Syntax

```php
public function fetchFirst(): Model|null
```

#### Example

```php
$user = $repository
     ->equals('email', 'joe.doe@gmail.com')
     ->first();
if ($user === null) {
    echo 'User not found';
} else {
    echo $user->name . ' <' . $user->email . '>';
}
```

## Paginate

#### Syntax

```php
public function paginate(): LengthAwarePaginator
```

#### Example

```php
$users = $repository
     ->isBetween('created_at', '2019-02-01', '2019-02-28')
     ->paginate();
foreach ($users as $user) {
    echo $user->name . ' <' . $user->email . '>' . PHP_EOL;
}
```

## Distinct

#### Syntax

```php
public function distinct(): Collection
```

#### Example

```php
$statuses = $repository
     ->select('name')
     ->isBetween('created_at', '2019-02-01', '2019-02-28')
     ->distinct();
foreach ($statuses as $status) {
    echo '[' . $status->name . ']' . PHP_EOL;
}
```