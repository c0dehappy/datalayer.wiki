#### Methods

* [Count](#Count)
* [Sum](#sum)
* [Maximun](#Maximun)
* [Minimun](#Minimun)
* [Average](#Average)
* [Distinct](#distinct)

    /**
     * Sum rows by column
     *
     * @param string $column
     * @return mixed
     */
    public function sum(string $column);

    /**
     * Get maximum value from column
     *
     * @param string $column
     * @return mixed
     */
    public function max(string $column);

    /**
     * Get minimum value from column
     *
     * @param string $column
     * @return mixed
     */
    public function min(string $column);

    /**
     * Get average value from column
     *
     * @param string $column
     * @return mixed
     */
    public function avg(string $column);

## Count

Count the number of rows.

#### Syntax

```php
public function count(): int;
```

#### Example

```php
$numRows = $repository
    ->where('active = 1')
    ->count();

echo $numRows . ' rows found';
```

## Sum

Sum the field's value.

#### Syntax

```php
public function sum(string $column): mixed
```

#### Example

```php
$total = $repository
     ->where('category_id = 2')
     ->sum('price');

echo 'Total: ' . $total; 
```

## Maximun

Get the maximun value from field.

#### Syntax

```php
public function max(string $column): mixed
```

#### Example

```php
$maximun = $repository
     ->where('paid_at IS NULL')
     ->max('canceled_at');
echo 'Max: ' . $maximun;
```

## Minimun

Get the minimun value from field.

#### Syntax

```php
public function min(string $column): mixed
```

#### Example

```php
$minimun = $repository
     ->min('birth_date');
echo 'Min: ' . $minimun;
```

## Average

Get the average from field.

#### Syntax

```php
public function avg(string $column): mixed
```

#### Example

```php
$average = $repository
     ->avg('age');
echo 'Average: ' . $average;
```