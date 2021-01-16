Segger's J-Link is in my personal view one of the best Debug-Probes you can get but it is not the only one. Here are some alternatives that also can work for you:

## ST-Link from ST Microcontroller or ST-Link clones from China

Use those products to debug boards that have a STM32 chip from ST. To use them there are two ways forward:

Use GDBServer from STMCube IDE

[STM32CubeIDE](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-ides/stm32cubeide.html)

or use 

[Open source version of the STMicroelectronics STlink Tools](https://github.com/stlink-org/stlink)

## Black Magic Probe (can also be flashed on a ST-Link or ST-Link Clone)

[Black Magic Probe on github](https://github.com/blacksphere/blackmagic )

## OpenOCD

http://openocd.org/[OpenOCD.org](http://openocd.org/)

[xPack OpenOCD](https://xpack.github.io/openocd/install/)

## Raspberry Pi as a Debug Probe (OpenOCD based)

[Raspberry Pi as Debug Probe (Bitbanging)](https://codensolder.com/blog/rip-swd-programmer)

and (possibly better performance):

[RaspberryPi as Debug Probe (SPI)](https://medium.com/@ly.lee/openocd-on-raspberry-pi-better-with-swd-on-spi-7dea9caeb590)