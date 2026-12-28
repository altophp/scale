# Getting started

This tour builds spacing tokens eight units apart, then aligns a value that
falls between two of them.

## Build the tokens

Save this script as `spacing.php` next to `vendor/`, then run
`php spacing.php`:

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Alto\Scale\Scale;

$spacing = Scale::linear(base: 0, increment: 8);

foreach ($spacing->range(1, 4) as $step => $value) {
    echo "space-$step: {$value}px\n";
}
```

```text
space-1: 8px
space-2: 16px
space-3: 24px
space-4: 32px
```

`range()` returns the steps from the first number to the second, both
included, keyed by step.

## Align a value

A design uses 30 pixels somewhere. `stepOf()` finds the nearest step, and
`snap()` returns its value:

```php
// Continued from the previous snippet.

echo $spacing->stepOf(30), "\n";
echo $spacing->snap(30), "\n";
```

```text
4
32
```

[Scales](scales.md) shows the other progressions, and [Lint values](linting.md)
checks a whole list of values at once.
