Avaliable for classes that extends `CodeHappy\DataLayer\Repository`.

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

#### Method

To debugs your queries.

#### Syntax

```php
public function toSql(): string;
```

#### Example 

PHP's way:

```php
$productRepository->newQuery()
    ->isEqualTo('category_id', 123)
    ->orIsEqualTo('brand_id', 456)
    ->toSql();
```

Output:

```sql
"SELECT * FROM "products" WHERE category_id = '123' OR brand_id = '456';"
```

---
[🡄 Advanced queries](advanced-queries) | [Cacheable 🡆](cacheable)