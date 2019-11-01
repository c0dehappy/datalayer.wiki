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

#### Generate the repository class

```sh
php artisan make:repository UserRepository
```

#### Generate the cache class

```sh
php artisan make:repository-cache CacheUserRepository
```
