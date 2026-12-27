# Square roots with Newton’s method

Newton’s method approximates the square root of a positive number by repeatedly averaging an estimate with the number divided by that estimate.

## Derivation

To find the positive root of `f(x) = x² − n`, start with `x > 0`. Substituting `f′(x) = 2x` into Newton’s update gives

```text
next = x − (x² − n) / (2x)
     = (x + n/x) / 2
```

## Example for √9

| Iteration | Estimate |
| ---: | ---: |
| 0 | 4.000000 |
| 1 | 3.125000 |
| 2 | 3.002500 |
| 3 | 3.000001 |
| 4 | 3.000000 |

## Stopping rule

Stop when the change between estimates falls below a chosen tolerance, and set a maximum iteration count. Check the answer by comparing the square of the estimate with the input.

For zero, return zero directly. A negative input has no real square root. Avoid a zero starting estimate because the update divides by it.

This repository is a worked mathematical explanation with no separate program.

---

[Explore my other projects](https://github.com/vaishnavikm12/vaishnavikm12#readme)
