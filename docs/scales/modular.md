# Modular scales

A modular scale multiplies each step by the same ratio, so neighbouring
values keep the same proportion: the classic scale for type sizes.

```php
use Alto\Scale\Ratio;
use Alto\Scale\Scale;

$type = Scale::modular(base: 16, ratio: Ratio::MajorThird);

echo json_encode($type->range(-2, 3));
```

```json
{"-2":10.24,"-1":12.8,"0":16,"1":20,"2":25,"3":31.25}
```

Step `n` is `base × ratio ^ n`: 16 × 1.25 = 20, then 20 × 1.25 = 25.

## Parameters

- `base` (float, `1.0`): the value of step 0. It must be positive. Zero and
  negative bases throw `ScaleException`.
- `ratio` (`Ratio` or float, `Ratio::PerfectFifth`): the multiplier between
  two steps. Zero, negative ratios and `1` throw `ScaleException`.

The scale exposes them as `base`, `ratio`, and `multiplier`, the ratio as a
float.

## Ratios

`Ratio` names thirteen ratios from music and typography:

| Ratio | Value | Ratio | Value |
| --- | --- | --- | --- |
| `MinorSecond` | 1.067 | `MinorSixth` | 1.6 |
| `MajorSecond` | 1.125 | `GoldenRatio` | 1.618 |
| `MinorThird` | 1.2 | `MajorSixth` | 1.667 |
| `MajorThird` | 1.25 | `MinorSeventh` | 1.778 |
| `PerfectFourth` | 1.333 | `MajorSeventh` | 1.875 |
| `AugmentedFourth` | 1.414 | `Octave` | 2 |
| `PerfectFifth` | 1.5 | | |

Three factories name a ratio for you:

```php
use Alto\Scale\Scale;

echo Scale::majorThird(16)->get(1), "\n";
echo Scale::perfectFifth(16)->get(1), "\n";
echo Scale::golden(16)->get(1), "\n";
```

```text
20
24
25.888
```

You can also pass a float, as in `Scale::modular(16, 1.4)`. Ratios between
zero and one give descending scales. A ratio of one would give every
step the same value.

## Derive another scale

`withBase()`, `withRatio()`, and `shift()` return a new scale and leave the
original as it was. `shift(2)` starts the new scale at step 2 of the
original:

```php
use Alto\Scale\Ratio;
use Alto\Scale\Scale;

$type = Scale::majorThird(16);

echo $type->withBase(14)->get(1), "\n";
echo $type->withRatio(Ratio::PerfectFifth)->get(1), "\n";
echo $type->shift(2)->get(0), "\n";
echo $type(2), "\n";
```

```text
17.5
24
25
25
```

A modular scale is callable: `$type(2)` returns `$type->get(2)`.

## Harmonic values

`areHarmonic()` tells whether two positive values sit a whole number of
steps apart on the scale, whatever its base:

```php
use Alto\Scale\Scale;

$type = Scale::majorThird(16);

var_dump($type->areHarmonic(16, 25));
var_dump($type->areHarmonic(16, 24));
```

```text
bool(true)
bool(false)
```

16 to 25 is two steps of 1.25; 16 to 24 falls between steps. The third
argument, `epsilon` (float, `0.001`), sets how far from a whole step the
distance may be.

## Limits and failures

- A modular scale looks up positive values only: `stepOf()` and `snap()`
  throw `ScaleException` for zero or a negative value.
- `areHarmonic()` returns `false` when either value is zero or negative.
