

```php
$queryString = new QueryString(request()->all());
$queryString
    ->allowedFields('id', 'username', 'email', 'registered_at')
    ->allowedFilters('id', 'username', 'email')
    ->allowedSorts('id', 'username')
    ->partialSearches('username', 'email')
    ->aliases([ 'username' => 'name', 'registered_at' => 'created_at' ])
    ->customerSearches([
        'starts_at' => ' 
    ]);

$results = $repository
    ->request($queryString)
    ->fetch();
```