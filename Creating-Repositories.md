* [Manual](#Manual)
* [Artisan Commands](#Artisan-Commands)

#### Manual

Creates the repository class:

```php
namespace App\Repositories;

use CodeHappy\DataLayer\Repository;
use App\User;

class UserRepository extends Repository
{
    public function model()
    {
         return User::class;
    }
}
```

#### Artisan Commands

Not implemented yet.

---
[🡄 Configuration](configuration) | [Creating Caching Repositories 🡆](creating-caching-repositories)
