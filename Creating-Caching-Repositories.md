* [Manual](#Manual)
* [Artisan Commands](#Artisan-Commands)

#### Manual

To create a Caching Repository class, you **must** to [create the Repository class](creating-repository) before.

The Caching Repository class:

```php
namespace App\Repositories\Users;

use CodeHappy\DataLayer\CacheRepository;

class CachingUserRepository extends CacheRepository
{
     public function timeToLive(): int
     {
          return 60; // You have to define the time to expire the cache
     }
}
```

You must define the Caching Repository at `App\Providers\AppServiceProvider` class:

```php
<?php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    public function register()
    {
        $this->app->singleton(\App\Repositories\CachingUserRepository::class, function () {
            $repository = app(\App\Repositories\UserRepository::class);
            return new \App\Repositories\CachingUserRepository(
                $repository, 
                $this->app['cache.store']
            );
        });
    }
}
```

#### Artisan Commands

Not implemented yet.

#### Usage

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