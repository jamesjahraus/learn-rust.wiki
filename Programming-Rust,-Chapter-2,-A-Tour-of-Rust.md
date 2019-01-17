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

### Writing and Running Unit Tests

The [#test] attribute will mark a function as test and will run with `$ cargo test` command.

```rust
fn gcd(mut n: u64, mut m: u64) -> u64 {
    assert!(n != 0 && m != 0);
    while m != 0 {
        if m < n {
            let t = m;
            m = n;
            n = t;
        }
        m = m % n;
    }
    n
}

#[test]
fn test_gcd() {
    assert_eq!(gcd(14, 15), 1);

    assert_eq!(gcd(2 * 3 * 5 * 11 * 17, 3 * 7 * 11 * 13 * 19), 3 * 11);
}
```

```bash
$ cargo test
...running 1 test
test test_gcd ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

### Handling Command-Line Arguments

```rust

```
traits