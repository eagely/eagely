### Hi, I'm eagely 👋

I'm a math student at the [University of Hagen](https://www.fernuni-hagen.de/english),
currently working on [Icy](https://github.com/eagely/icy), a pure functional programming language designed for scientific computing, written in Rust.

Here's exponential decay (`y' = -y`) solved in Icy using Euler's method:

```hs
solve f dt 0 y = y;
solve f dt n y = solve f dt (n - 1) (y + dt * f y);
decay y = -y;

result = solve decay 0.01 100 1.0;
```
