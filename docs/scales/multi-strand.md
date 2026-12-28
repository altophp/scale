# Multi-strand scales

A multi-strand scale interleaves several bases that share one ratio, so two
families of values grow together: body sizes from 16 and caption sizes from
12, say.

```php
use Alto\Scale\Ratio;
use Alto\Scale\Scale;

$sizes = Scale::strands(bases: [16, 12], ratio: Ratio::PerfectFifth);

echo implode(', ', $sizes->range(0, 5)), "\n";
```

```text
12, 16, 18, 24, 27, 36
```

The steps take each base in increasing order, then multiply by the ratio and
start again: 12, 16, then 12 × 1.5 = 18 and 16 × 1.5 = 24.

The scale keeps the positive bases only, without duplicates, sorted: the
order of the array changes nothing. Lookup returns the step of the closest
value across all strands:

```php
// Continued from the previous snippet.

echo $sizes->stepOf(25), "\n";
echo $sizes->snap(25), "\n";
```

```text
3
24
```

- The ratio defaults to `Ratio::MajorThird` and must be greater than 1.
- At least one base must be positive.

Both throw `ScaleException` otherwise. Lookup returns step 0 for a value that
is zero or negative.
