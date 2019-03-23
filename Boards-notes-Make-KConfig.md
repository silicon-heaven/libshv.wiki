# Make KConfig
``` sh
cd tools/kconfig-frontends
autoreconf -fi  
./configure --disable-shared --enable-static --enable-frontends=kconf,conf,mconf --prefix=$HOME/.local
make
make install
```