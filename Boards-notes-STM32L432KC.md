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
> program /home/fanda/proj/nx/nuttx/nuttx verify reset
```
connect to serial console (press ENTER twice to show prompt)
```sh
minicom -D /dev/ttyACM0 
```
