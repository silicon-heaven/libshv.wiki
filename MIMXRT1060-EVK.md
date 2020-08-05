# MIMXRT1060-EVK: i.MX RT1060 Evaluation Kit

compile Nuttx
```sh
cd /home/fanda/proj/nx/nuttx
make distclean
./tools/configure.sh imxrt1060-evk:nsh
make menuconfig 
make
```
Add udev rules for CMSIS DAP https://arm-software.github.io/CMSIS_5/DAP/html/index.html

[cmsis-dap.rules](files/cmsis-dap.rules)
```sh
cp cmsis-dap.rules /etc/udev/
cd /etc/udev/rules.d && ln -s ../cmsis-dap.rules 89-cmsis-dap.rules && udevadm control --reload-rules
```
Compile openOCD
```sh
git clone https://git.code.sf.net/p/openocd/code openocd-code
cd openocd-code
./bootstrap
cd ..
mkdir build && cd build
../openocd-code/configure --enable-maintainer-mode --prefix=/opt/openocd \                                                                                                                     
  --enable-ftdi --enable-parport --enable-usbprog --enable-cmsis-dap \
  --enable-ep93xx --enable-at91rm9200 --enable-jlink --enable-arm-jtag-ew \
  --enable-rlink --enable-usb_blaster_libftdi --enable-vsllink
make
make install
```
run openOCD 

[imxrt.cfg](files/imxrt.cfg)
```sh
/opt/openocd/bin/openocd -d -f imxrt.cfg
```
connect to openOCD
```sh
telnet localhost 4444
```
command openOCD via telnet to flash device unfortunatell doesn't work with current version of openOCD, so following command probably will not work.
```sh
> program /home/fanda/proj/nx/nuttx/nuttx verify reset
```
connect to serial console (press ENTER twice to show prompt)
```sh
tio /dev/ttyACM0 
```
Launch GDB
```sh
gdb-multiarch /home/fanda/proj/nx/nuttx/nuttx
```
Connect gdb to target from gdb prompt
```
target remote localhost:3333
```