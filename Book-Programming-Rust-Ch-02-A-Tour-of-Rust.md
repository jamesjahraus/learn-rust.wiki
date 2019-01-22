[Programming Rust Fast, Safe Systems Development](http://shop.oreilly.com/product/0636920040385.do)

_Notes for Programming Rust Fast, Safe Systems Development._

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
/// The use declarations birng the two _traits_ Write and FromStr into scope.
/// A trait is a collection of methods that types can implement.
use std::io::Write;
use std::str::FromStr;

fn main() {
    /// Declare a mutable local var numbers, and initialize it to an empty vector.
    /// Vec is like a python list.
    let mut numbers = Vec::new();

    /// std::env::args returns an iterator
    /// The first values produced by the iterator returned by std::env::args
    /// is the name of the program being run so we skip(1) it.
    for arg in std::env::args().skip(1) {
        numbers.push(u64::from_str(&arg).expect("error parsing argument"));
    }

    if numbers.len() == 0 {
        writeln!(std::io::stderr(), "Usage: gcd NUMBER ...").unwrap();
        std::process::exit(1);
    }

    let mut d = numbers[0];
    for m in &numbers[1..] {
        d = gcd(d, *m);
    }

    println!("The greatest common divisor of {:?} is {}", numbers, d);
}
```

```bash
$ cargo run 42 56
... The greatest common divisor of [42, 56] is 14
```