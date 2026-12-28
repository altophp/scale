# Check values against a scale

A list of sizes drifts as a design grows. `ScaleLinter` checks each value
against a scale: the nearest step, the value it should have, and how far it
is.

```php
use Alto\Scale\Scale;
use Alto\Scale\ScaleLinter;

$linter = new ScaleLinter(scale: Scale::linear(0, 8), tolerance: 0.5);

foreach ($linter->lint([8, 15, 24.2]) as $entry) {
    printf(
        "%s: step %d, suggested %s, off by %s, %s\n",
        $entry['original'],
        $entry['step'],
        $entry['suggested'],
        round($entry['deviation'], 2),
        $entry['isValid'] ? 'valid' : 'invalid',
    );
}
```

```text
8: step 1, suggested 8, off by 0, valid
15: step 2, suggested 16, off by 1, invalid
24.2: step 3, suggested 24, off by 0.2, valid
```

`lint()` returns one entry per positive value, in order, and skips zero and
negative values. Each entry holds:

- `original` (float): the value checked.
- `step` (int): the nearest step.
- `suggested` (float): the value of that step.
- `deviation` (float): the distance between the two.
- `isValid` (bool): `true` when the deviation is at most the tolerance.

## Parameters

- `scale` (`ScaleInterface` or `null`, `null`): the scale to check against.
  Without one, the linter guesses it from the values, as in
  [Guess a scale](guessing.md).
- `tolerance` (float, `0.05`): the largest deviation a valid value may have,
  in the unit of the values. Without a scale, it is also the tolerance of the
  guess.

## Fix the values

`fix()` returns the values with each positive one snapped to its step, and
zero and negative values kept as they are:

```php
use Alto\Scale\Scale;
use Alto\Scale\ScaleLinter;

$linter = new ScaleLinter(scale: Scale::linear(0, 8));

echo implode(', ', $linter->fix([8, 15, 0, 24.2]));
```

```text
8, 16, 0, 24
```
