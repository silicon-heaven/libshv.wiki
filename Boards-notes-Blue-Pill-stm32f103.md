# Blue Pill stm32f103
## ST-Link
![st-link-connect-to-blue-pill](images/st-link-connect-to-blue-pill.png)

Nuttx can be configured to provide serial port via device USB.
```
./tools/configure.sh stm32f103-minimum/usbnsh
```
```
openocd -f /usr/share/openocd/scripts/interface/stlink-v2.cfg -f /usr/share/openocd/scripts/target/stm32f1x.cfg
```
connect to openOCD
```sh
telnet localhost 4444
```
command openOCD via telnet to flash device
```sh
> program /home/fanda/proj/nx/nuttx/nuttx verify reset
```
unplug and plug USB
```
minicom -D /dev/ttyACM0
```
or
```
tio /dev/ttyACM0
```
press Enter 3 times

