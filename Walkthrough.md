(Note that this assumes the `-cheat` flag. I have added it for visual clarity.)

With such a limited set of operators, it is a good thing to define our ordinary operators. We can do unary negation as `0 - a`, which is equivalent to pushing a zero, moving it under `a`, and performing subtraction. Symbolically, `0~-`. Let `_` be unary negation. We define a new operator as thus:

    0~- = _;

(Note this only replaces future instances of `_` with `0~-`.)

Observing that `a + b` = `-(a - b)`, we can now define `a + b` as `a - _b`:

    0~- = _;
    _-  = +;  ` or 0~--

If one knows their logarithms well, one might remember that `exp(ln(a) + ln(b)) = a * b`. Thus, multiplication follows as such:

    0~-   = _;
    _-    = +;  ` equiv 0~--
    |~|+e = x;  ` equiv |~|0~--e

We use `x` here because `*` is input. Now, we can define exponentiation `a ^ b` as `exp(b * ln(a))`, which is `exp(exp(ln(a) + ln(ln(b))))`.

    0~-   = _;
    _-    = +;  ` equiv 0~--
    |~|+e = x;  ` equiv |~|0~--e
    ~|xe  = ^;  ` equiv ||~|+ee equiv ||~|0~--ee