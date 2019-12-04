#### Usage

Add the trait `CodeHappy\DataLayer\Traits\Debugable` into the repository:

```php
<?php

namespace App\Repositories;

use CodeHappy\DataLayer\Repository;
use CodeHappy\DataLayer\Traits\Debugable;

class UserRepository extends Repository
{
    use Debugable;
}
```