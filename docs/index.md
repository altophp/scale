# ALTO Scale

ALTO Scale turns a progression into the values of a design system: type
sizes, spacing, grid steps. Pick a scale, then read its steps or snap any
value to the nearest one.

```php
use Alto\Scale\Scale;

$type = Scale::majorThird(16);

echo $type->get(2), "\n";
echo $type->snap(19.8), "\n";
```

```text
25
20
```

A major third multiplies each step by 1.25 from a base of 16: step 2 is 25,
and 19.8 snaps to step 1, which is 20.

## Documentation

- [Installation](installation.md): requirements, install, verify.
- [Getting started](getting-started.md): build spacing tokens and align a
  value.
- [Scales](scales.md): the four progressions and the operations they share.
- [Guess a scale](guessing.md): find the scale behind existing values.
- [Lint values](linting.md): check values against a scale and fix them.
