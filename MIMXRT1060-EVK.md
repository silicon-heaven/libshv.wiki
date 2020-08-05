# MIMXRT1060-EVK: i.MX RT1060 Evaluation Kit

compile Nuttx
```sh
cd /home/fanda/proj/nx/nuttx
make distclean
./tools/configure.sh stm32f746g-disco/fb
make qconfig 
make
```
run openOCD
```sh
~/proj/openocd/build/src/openocd -s ~/proj/openocd/openocd-code/tcl -f interface/stlink.cfg -f target/stm32f7x.cfg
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
or
```sh
tio /dev/ttyACM0 
```
Run frame buffer test in `nsh`
```sh
nsh> fb
```
