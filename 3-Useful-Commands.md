### Build

| **Description** | **Command** |
--- | --- 
| compile a file | `$ rustc main.rs` |
| run the executable | `$ ./main` |
| create new package, not library, use --bin flag for executable | `$ cargo new --bin hello` |
| build project | `$ cargo build` |
| compile and run project | `$ cargo run` |
| run the executable | `$ ./target/debug/hello` |
| check code to see if it compiles without creating an executable | `$ cargo check` |
| clean up the generated target executable files | `$ cargo clean` |


### Quality

| **Description** | **Command** |
--- | --- 
| read a local copy of the documentation | `$ rustup doc` |
| run all tests | `$ cargo test` |
| format all files in the package | `$ cargo fmt` |