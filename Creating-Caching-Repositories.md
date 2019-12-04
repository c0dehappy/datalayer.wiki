Both of `CodeHappy\DataLayer\Repository` and `CodeHappy\DataLayer\CacheRepository` have the same methods. The `CacheRepository` applies the Decorator Pattern over `Repository` class.

#### Example

```php
$user = $cacheRepository->create([
    'name' => 'Joe Doe',
    'email' => 'joe.doe@gmail.com',
    'active' => 1,
]);

$users = $cacheRepository
    ->where('active = 1')
    ->fetch();
foreach ($users as $user) {
    echo $user->name . ' <' . $user->email . '>' . PHP_EOL;
}
```


---
[🡄 Creating Repositories](creating-repositories) | [Insert a Row 🡆](insert-a-row)