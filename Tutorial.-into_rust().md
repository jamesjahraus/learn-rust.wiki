[into_rust()](http://intorust.com/)

[The Rust Playground](https://play.rust-lang.org)

### Hello, world!

```rust
// Goals:
// - change to greet you by name
// - introduce a variable `name` and insert this into the format string
// - try `println!("{}", name)` vs `println!("{:?}", name)` and see what the difference is

fn main() {
    let name = format!("JJ");
    greet(name);
    greet(name);
}

fn greet(name: String) {
    println!("{}", name);
}
```


### Ownership

--- | --- | ---
| Non-copyable: values move from place to place. | Example: money |
