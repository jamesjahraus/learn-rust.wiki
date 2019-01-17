[Programming Rust Fast, Safe Systems Development](http://shop.oreilly.com/product/0636920040385.do)

_Notes for Programming Rust Fast, Safe Systems Development._

> Table of Contents
* [Chapter 2 - A Tour of Rust](#chapter-2---a-tour-of-rust)


## Chapter 2 - A Tour of Rust

### A Simple Function

tree for an executable project:
```
── hello
    ├── Cargo.lock
    ├── Cargo.toml
    └── src
        └── main.rs
```

/src/main.rs
fn gcd(...

#[test]
fn test_gcd(...

fn main(...

"If a function body ends with an expression that is _not_ followed by a semicolon, that's the function's return value."
```rust
{
    println!("evaluating cos x");
    x.cos()
}
```
_this function will return x.cos()_