## Compiler
Bld is built using the Rust programming language so you will need a [Rust installation](https://www.rust-lang.org/tools/install) in order to compile it.

## External dependencies
Additionally the project requires some external dependencies:
- build-essential
- pkg-config
- libssl-dev
- libsqlite3-dev
- (optional) docker

> The package names are for Debian based distributions, install the appropriate packages on your distribution of choice.

## Build instructions
Once you have installed all of the above, you can build the project as follows
```bash
$ git clone https://github.com/kostas-vl/bld.git
$ cd bld
$ cargo build --release
$ ./target/release/bld --version
```

> The project currently targets only Linux. It has not been tested on Windows or Macos.