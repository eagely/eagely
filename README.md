### Hi, I'm eagely 👋

I'm building [Icy](https://github.com/eagely/icy), a pure functional programming language for scientific computing, written in Rust.

Here's an example of what it looks like:

```hs
map f [] = [];
map f (cons x xs) = cons (f x) (map f xs);

enum Color { Red, Green, Blue };

isWarm (cons (Color.Red | Color.Green) _) = true;
isWarm _ = false;
```
