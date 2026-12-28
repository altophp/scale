# Fibonacci scales

A Fibonacci scale follows the Fibonacci sequence, each value the sum of the
two before it, times an optional multiplier.

```php
use Alto\Scale\Scale;

echo implode(', ', Scale::fibonacci()->range(0, 8));
```

```text
0, 1, 1, 2, 3, 5, 8, 13, 21
```

With a multiplier, the sequence counts in a larger unit:

```php
use Alto\Scale\Scale;

$rhythm = Scale::fibonacci(multiplier: 4);

echo $rhythm->get(5), "\n";
echo $rhythm->stepOf(19), "\n";
echo $rhythm->snap(19), "\n";
```

```text
20
5
20
```

Negative steps follow the negafibonacci sequence, with alternating signs:

```php
use Alto\Scale\Scale;

echo implode(', ', Scale::fibonacci()->range(-5, -1));
```

```text
5, -3, 2, -1, 1
```

Lookup returns step 0 for a value that is zero or negative. The multiplier
must be positive: `Scale::fibonacci(0)` throws `ScaleException`.
