
| **Build** | **Command** |
--- | --- 
| compile a file | `$ rustc main.rs` |
| run the executable | `$ ./main` |
| create new package, not library, use --bin flag for executable | `$ cargo new --bin hello` |
| build project | `$ cargo build` |
| compile and run project | `$ cargo run` |
| run the executable | `$ ./target/debug/hello` |
| check code to see if it compiles without creating an executable | `$ cargo check` |
| clean up the generated target executable files | `$ cargo clean` |
| **Quality** | **Command** |
--- | --- 
| format all files in the package | `$ cargo fmt` |
| run all tests | `$ cargo test` |
| read a local copy of the documentation | `$ rustup doc` |