# STM32L432KC

compile
```sh

```
run openOCD
```sh
cd ~/proj/openocd/openocd-code/tcl
~/proj/openocd/build/src/openocd -f interface/stlink.cfg -f target/stm32l4x.cfg
```
connect to openOCD
```sh
telnet localhost 4444
```
command openOCD via telnet to flash device
```sh
> program /home/fanda/proj/mbed-proj/first-program/BUILD/MTS_DRAGONFLY_F411RE/GCC_ARM/nuttx.elf verify reset
```

