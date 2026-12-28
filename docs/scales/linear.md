# Linear scales

A linear scale adds the same increment at every step: the scale of baseline
grids and fixed spacing.

```php
use Alto\Scale\Scale;

$grid = Scale::linear(base: 0, increment: 8);

echo json_encode($grid->range(-1, 4));
```

```json
{"-1":-8,"0":0,"1":8,"2":16,"3":24,"4":32}
```

Step `n` is `base + n × increment`. A linear scale holds zero and negative
values.

Lookup rounds to the nearest step, and a value exactly between two steps
goes to the step away from the base:

```php
use Alto\Scale\Scale;

$grid = Scale::linear(base: 0, increment: 8);

echo $grid->stepOf(19), ' ', $grid->snap(19), "\n";
echo $grid->stepOf(20), ' ', $grid->snap(20), "\n";
echo $grid->stepOf(-12), ' ', $grid->snap(-12), "\n";
```

```text
2 16
3 24
-2 -16
```

The increment must be positive: `Scale::linear(0, 0)` throws
`ScaleException`.
