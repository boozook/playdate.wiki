## Hardware

Cortex M7 _(M7F?)_, 16MB of RAM

| rev 	| links                                     	| MHz                     	| FPU precision 	|
|-----	|-------------------------------------------	|-------------------------	|---------------	|
| A   	| [STM32F746][] ([Datasheet][STM32F746-ds]) 	| 180 MHz (up to 216 MHz) 	| SP            	|
| B   	| [STM32H7B0][] ([Datasheet][STM32H7B0-ds]) 	| ??? MHz (up to 280 MHz) 	| DP            	|


Links:
- [Playdate Wiki :: Hardware][playdate-wiki]
- [rustc target][thumbv7em-none-eabi]
- [Rev Checker][revchecker]


## FPU

* RevA has single precision FPU
* RevB has double-precision FPU

So, target feature is VFPv5 _([issue][VFP5-rustc-issue], [VFP explanation][arm-vfp])_, but downgrade to ≈VFPv2 needed to run on RevA disabling `f64`.

To disable FPU usage entirelly just enable `soft-float` target-feature.


## Rustc Target

triple: `thumbv7em-none-eabihf`

features: <!-- TODO -->
- short enums
- hard float (opt)

entry point: `eventHandlerShim` : `extern "C" fn (api: *const PlaydateAPI, e: PDSystemEvent, kc: u32) -> c_int`




[playdate-wiki]: http://playdate-wiki.com/wiki/Playdate#Hardware
[revchecker]: https://rae.wtf/revchecker/
[arm-vfp]: https://embeddedartistry.com/blog/2017/10/11/demystifying-arm-floating-point-compiler-options/
[thumbv7em-none-eabi]: https://github.com/rust-lang/rust/blob/master/src/doc/rustc/src/platform-support/thumbv7em-none-eabi.md
[STM32F746]: https://www.st.com/en/microcontrollers-microprocessors/stm32f746ng.html
[STM32H7B0]: https://www.st.com/en/microcontrollers-microprocessors/stm32h7b0-value-line.html
[STM32H7B0-ds]: https://www.st.com/resource/en/datasheet/stm32h7b0ab.pdf
[STM32F746-ds]: https://www.st.com/resource/en/datasheet/stm32f746ng.pdf
[VFP5-rustc-issue]: https://github.com/rust-lang/rust/issues/127449
