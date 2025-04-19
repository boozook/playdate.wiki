👋🏻 Hi and welcome!

A small but important disclaimer.
This project is not intended to teach you the language and tools (toolchains such as rust, llvm, gcc), system programming, gamedev and all other related stuff.
It assumes that you already know it all at a sufficient level.

This wiki collects notes useful for using this project, but also for Playdate-aimed development in general.



## Prerequisites

Almost all crates in the repository require a nightly toolchain.
1. Because it uses a nightly permanently unstable feature `build-std`
2. Because not an ounce of fear or danger is given by the nightly toolchain, then why not.
  _If this scares you, just research what a nightly channel exactly is and how it differs from a stable channel._

<abbr title="Minimal Nightly Rust Version">MNRV</abbr>:
All tests are run on a nightly toolchain [__that specified version__][mnrv].

So, you'll need following for the most of the crates here:
1. Rust __nightly__ toolchain (rustup is optional, but highly recommended)
1. [Playdate SDK][sdk]
	- for the [playdate-sys][] and tools, ensure that env var `PLAYDATE_SDK_PATH` points to the SDK root.
	_This is optional, but good way to help the tools to find SDK, and also useful if you have more then one version of SDK._
1. Follow the [official documentation][sdk-prerequisites]
	- Ensure that `arm-none-eabi-gcc` or `gcc-arm-none-eabi` in your `PATH`
1. Follow the instructions for [playdate-sys][]
1. Follow the instructions for [cargo-playdate][]


[mnrv]: https://github.com/boozook/playdate/blob/main/rust-toolchain.toml#L2
[playdate-sys]: https://crates.io/crates/playdate-sys
[cargo-playdate]: https://crates.io/crates/cargo-playdate
[sdk]: https://play.date/dev/#cardSDK
[sdk-prerequisites]: https://sdk.play.date/Inside%20Playdate%20with%20C.html#_prerequisites
