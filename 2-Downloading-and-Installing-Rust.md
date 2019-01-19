* [rust-lang.org/tools/install](https://www.rust-lang.org/tools/install)

* [The Rust Programming Language - Installation](https://doc.rust-lang.org/book/ch01-01-installation.html)

* [rustup: the Rust toolchain installer](https://github.com/rust-lang/rustup.rs)


To add ~/.cargo/bin to path in fish (if using fish):
```
> set -U fish_user_paths $HOME/.cargo/bin $fish_user_paths
```
see: [fishshell.com/docs/current/tutorial.html#tut_path](https://fishshell.com/docs/current/tutorial.html#tut_path)


post install confirmation
```
$ cargo --version
$ rustc --version
$ rustdoc --version
$ rustup --version
```


to upgrade rust run:
```
$ rustup update
```


[github.com/rust-lang/rustfmt](https://github.com/rust-lang/rustfmt)
```
$ rustup component add rustfmt
$ rustfmt --help
$ rustfmt filename
$ cargo fmt
```


[github.com/rust-lang/rust-clippy](https://github.com/rust-lang/rust-clippy)
```
$ rustup component add clippy
$ cargo clippy
```


man pages
```
rust
$ rustup man [command]

unix
$ man [command] 
```