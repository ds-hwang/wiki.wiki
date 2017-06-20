# Build
## Env
```
export WLD=/media/sdb/workspaceb/mesa/install
export PKG_CONFIG_PATH=$WLD/lib/pkgconfig/:$WLD/share/pkgconfig
export LD_LIBRARY_PATH=$WLD/lib
```

## libdrm
```
$ git clone http://anongit.freedesktop.org/git/mesa/drm.git && cd drm
$ ./autogen.sh  --enable-udev --enable-libkms --prefix=$WLD
$ make -j 80 && make install
```

## Mesa
```
$ git clone http://anongit.freedesktop.org/git/mesa/mesa.git && cd mesa
$ ./autogen.sh --prefix=$WLD --enable-gles2 --disable-gallium-egl \
--with-egl-platforms=surfaceless --disable-dri3 --enable-shared-glapi \
--enable-texture-float --with-driver=dri --disable-glu --disable-glut --without-demos \
--disable-option-checking --disable-glx --enable-glx-tls --disable-nouveau --disable-gbm --with-gallium-drivers= \
--with-dri-drivers=i915,i965 --with-vulkan-drivers=intel
$ make -j 80 && make install
```

## minigbm
```
$ git clone https://chromium.googlesource.com/chromiumos/platform/minigbm && cd minigbm
$ export DRV_I915=1
$ make CFLAGS=-DDRV_I915=1
$ make install DESTDIR=$WLD LIBDIR=lib/
``` 

## Vulkan-LoaderAndValidationLayers
```
$ git clone https://github.com/KhronosGroup/Vulkan-LoaderAndValidationLayers.git && cd Vulkan-LoaderAndValidationLayers
$ mkdir build && cd build
$ cmake -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=$WLD ../
$ make -j 80 && make install
```

## build reference
* [Building HWC](https://docs.google.com/document/d/126VMiMhxn-EE8tuBTEZHrMswi2shimrtuMa3DawMZbA)