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

Type | Example
--- | ---
**Non-copyable:** Values move from place to place. | money
**Clone:** Run custom code to make a copy. | strings
**Copy:** Type is implicitly copied when referenced. | integers or floating point numbers

```rust
fn main() {
    let (adjective, name) = two_words();
    let name = format!("{} {}", adjective, name);
    print_out(name);
}

fn two_words() -> (String, String) {
    (format!("fellow"), format!("Rustaceans"))
}

fn remove_vowels(name: String) -> (String, String) {
    // Goal #1: What is needed here to make this compile?
    let mut output = String::new();
    for c in name.chars() {
        match c {
            'a' | 'e' | 'i' | 'o' | 'u' => {
                // skip vowels
            }
            _ => {
                output.push(c);
            }
        }
    }
    (output, name)
}

fn print_out(name: String) {
    let (devowelized_name, name) = remove_vowels(name);
    ///let devowelized_name = remove_vowels(name);
    // println!("Removing vowels yields {:?}", devowelized_name);

    // Goal #2: What happens when you uncomment the `println` below?
    // Can you change the code above so that the code below compiles
    // successfully?
    //
    println!("Removing vowels from {:?} yields {:?}", name, devowelized_name);

    // Extra credit: Can you do it without copying any data?
    // (Using only ownership transfer)
}
```


### Shared Borrows

