* [Manual](#Manual)
* [Artisan Commands](#Artisan-Commands)

#### Manual

Creates the Interface class:

```php
namespace App\Repositories\Users;

use CodeHappy\DataLayer\Contracts\RepositoryInterface;

interface UserRepositoryInterface extends RepositoryInterface
{
}
```

Creates the repository class:

```php
namespace App\Repositories\Users;

use CodeHappy\DataLayer\Repository;
use App\Repositories\Users\UserRepositoryInterface;
use App\User;

class UserRepository extends Repository implements UserRepositoryInterface
{
    public function model()
    {
         return User::class;
    }
}
```

If you want to create a Cache class:

```php
namespace App\Repositories\Users;

use CodeHappy\DataLayer\CacheRepository;

class CacheUserRepository extends CacheRepository
{
     public abstract function timeToLive(): int
     {
          return 60; // in seconds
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