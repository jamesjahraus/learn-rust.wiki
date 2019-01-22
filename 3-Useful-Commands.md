
| **Build** | **Command** |
--- | --- 
| create a new package directory hello, --bin executable, not library | `$ cargo new --bin hello` |
| compile a file | `$ rustc main.rs` |
| run the executable | `$ ./main` |
| compile and run a project | `$ cargo run` |
| run the executable | `$ ./target/debug/hello` |
| check code to see if it compiles without creating an executable | `$ cargo check` |
| format all files in the package | `$ cargo fmt` |
| clean up the generated target executable files | `$ cargo clean` |
| run all tests | `$ cargo test` |
| read a local copy of the documentation | `$ rustup doc` |