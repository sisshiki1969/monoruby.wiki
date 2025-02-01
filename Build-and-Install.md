## Build and run

### (1) Install nightly Rust.

First of all, install Rust nightly.
[Check here to install Rust](https://www.rust-lang.org/ja/tools/install)

_Caution!!_ **only nightly Rust works** for monoruby.
[See here to work with nightly Rust](https://rust-lang.github.io/rustup/concepts/channels.html#working-with-nightly-rust).

### (2) Clone this repository.

```sh
> git clone https://github.com/sisshiki1969/monoruby.git
> cd monoruby
```

### (3) Build and run monoruby.

```sh
> cargo run test.rb
```

or

```sh
> cargo run --release -- test.rb
```

for release build.

one liner.

```sh
> cargo run -- -e "puts 100"
```

### (4) Launch REPL.

```sh
> cargo run --bin irm
```

or

```sh
> bin/irm
```

## Install

To install monoruby,

```sh
> cargo install --path monoruby
```

Now, you can play with monoruby,

```sh
> monoruby test.rb
```

and its REPL.

```sh
> irm
```
