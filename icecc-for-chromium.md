# make android toolchain for icecc
* DON'T FOLLOW. WIP

* make toolchain
```
> cd src/third_party/android_tools/ndk/toolchains/arm-linux-androideabi-4.6/prebuilt/linux-x86_64/bin
> /usr/lib/icecc/icecc-create-env --gcc /home/dshwang/workspace/chromium/blink/src/third_party/android_tools/ndk/toolchains/arm-linux-androideabi-4.6/prebuilt/linux-x86_64/bin/arm-linux-androideabi-gcc /home/dshwang/workspace/chromium/blink/src/third_party/android_tools/ndk/toolchains/arm-linux-androideabi-4.6/prebuilt/linux-x86_64/bin/arm-linux-androideabi-g++
```

* move right place
```
> mv 3573498574395.tar.gz ~/bin/icecc/arm-linux-androideabi-toolchain.tar.gz
```

* set env
```
export ICECC_VERSION=/home/dshwang/bin/icecc/icecc_environment.tar.gz,/home/dshwang/bin/icecc/arm-linux-androideabi-toolchain.tar.gz=arm-linux-andideabi
export ICECC_CC=arm-linux-androideabi-gcc
export ICECC_CXX=arm-linux-androideabi-g++
```

* make standalone toolchain
```
./make-standalone-toolchain.sh --toolchain=arm-linux-androideabi-4.6 --platform=android-14  --system=linux-x86_64 --ndk-dir=/home/dshwang/exthdd/android/android-ndk-r9d
```

# clang on icess

* [clang dev](http://llvm.org/apt/)
* [ubuntu bug for icecc with clang](https://github.com/icecc/icecream/issues/58)
* [Nico's answer distcc + clang](https://groups.google.com/a/chromium.org/forum/#!topic/clang/WR07rBBzGuk)


# Reference
* [icecc wiki](https://github.com/icecc/icecream#cross-compiling-for-multiple-targets-in-the-same-environment-using-icecream)
* [icecc android fork](https://github.com/ragner/icecream/wiki/Android-build)

