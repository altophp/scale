# Scales and their common operations

A scale gives a value to every whole step, from a rule: multiply by a ratio,
add an increment, follow the Fibonacci sequence. Choose the rule that links
two neighbouring values of your design.

| Scale | Next step | Factory | Typical use |
| --- | --- | --- | --- |
| [Modular](scales/modular.md) | Multiplies by a ratio | `Scale::modular()` | Type sizes |
| [Linear](scales/linear.md) | Adds an increment | `Scale::linear()` | Spacing, grids |
| [Fibonacci](scales/fibonacci.md) | Next Fibonacci number | `Scale::fibonacci()` | Integer rhythms |
| [Multi-strand](scales/multi-strand.md) | Next base, then ratio | `Scale::strands()` | Several coordinated bases |

## Common operations

Every scale implements `ScaleInterface` and answers the same four calls:

```php
use Alto\Scale\Scale;

$type = Scale::majorThird(16);

echo $type->get(1), "\n";
echo $type->stepOf(24), "\n";
echo $type->snap(24), "\n";
echo json_encode($type->range(-1, 2)), "\n";
```

```text
20
2
25
{"-1":12.8,"0":16,"1":20,"2":25}
```

- `get(int $step)`: the value of a step. Step 0 is the base; negative steps
  go below it.
- `stepOf(float $value)`: the nearest step to a value.
- `snap(float $value)`: the value of that nearest step.
- `range(int $min, int $max)`: the steps from `$min` to `$max`, both
  included, keyed by step. It throws `ScaleException` when `$min` is greater
  than `$max`.

A scale also iterates over its steps 0 to 10:

```php
use Alto\Scale\Scale;

echo implode(' ', iterator_to_array(Scale::fibonacci()));
```

```text
0 1 1 2 3 5 8 13 21 34 55
```

## Accept any scale

Type a parameter with `ScaleInterface` to take any of the four:

```php
use Alto\Scale\Scale;
use Alto\Scale\ScaleInterface;

function tokens(ScaleInterface $scale): string
{
    return implode(', ', $scale->range(1, 4));
}

echo tokens(Scale::linear(0, 4)), "\n";
echo tokens(Scale::majorThird(16)), "\n";
```

```text
4, 8, 12, 16
20, 25, 31.25, 39.0625
```

The scales differ in the values they look up: a modular scale needs a
positive value, a linear scale accepts zero and negative values, and the
Fibonacci and multi-strand scales return step 0 for a value that is zero or
negative.

## Immutable values

A scale never changes once built. The modular scale derives new scales with
`withBase()`, `withRatio()`, and `shift()`; see
[Modular scales](scales/modular.md#derive-another-scale).
