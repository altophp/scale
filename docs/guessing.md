# Guess the scale of existing values

An existing design often follows a scale nobody wrote down. `ScaleGuesser`
finds the modular scale behind a list of values: the average ratio between
neighbours, a named `Ratio` when one is close, and a base.

```php
use Alto\Scale\ScaleGuesser;

$scale = (new ScaleGuesser())->guess([15.9, 20.1, 24.8, 31.5]);

printf("base %.3f, ratio %s\n", $scale->base, $scale->ratio->name);
```

```text
base 15.995, ratio MajorThird
```

The guesser sorts the values and keeps each positive value once.
The base is an estimate: here it sits near 16, a value the list never holds.

## Tolerance

`tolerance` (float, `0.05`) is how far the average ratio may be from a named
`Ratio` to take its name. When no named ratio is that close, the scale keeps
the average as a float:

```php
use Alto\Scale\ScaleGuesser;

$scale = (new ScaleGuesser(tolerance: 0.01))->guess([10, 14, 19.6]);

var_dump($scale->ratio);
```

```text
float(1.4)
```

`Scale::guess()` runs the guesser with the default tolerance.

## Align the values

`align()` snaps each positive value to the scale, and keeps zero and negative
values as they are. Without a scale, it guesses one from the same values:

```php
use Alto\Scale\Scale;
use Alto\Scale\ScaleGuesser;

$values = [15.9, 20.1, 0, 24.8, 31.5];

echo implode(', ', (new ScaleGuesser())->align($values, Scale::majorThird(16)));
```

```text
16, 20, 0, 25, 31.25
```

## Limits and failures

- Guessing needs two different positive values; it throws `ScaleException`
  with fewer.
- The guesser finds modular scales only: use a linear scale directly for
  values that cross zero.
- Check the base and ratio before you build on them: the guess is an
  average, which an outlier moves.
