* This doc is originally written by rakuco, and amended by me.


# Use custom icecream from git.
* REASON: Ubuntu 15.10 uses icecc 1.0.1, which is not sufficient for clang and Android build.
* The current stable version does not support the "cross compiling for multiple targets in the same environment" feature that which mean ICECC_VERSION can point out multiple toolchains for each platform, so you have to clone and build a newer icecc yourself.
```
$ git clone https://github.com/icecc/icecream.git
$ cd icecream
$ ./autogen.sh
$ ./configure --prefix=/where/you/want/to/install
$ make && make install
```

If you're using a Debian-based distro, or basically any distro that uses sysv rc files to start iceccd and reads icecc.conf to configure the daemon, you can tell it to use your iceccd binary instead of the system-wide one. As root:
* Stop iceccd if it's running. ``` > sudo service iceccd stop```
* Edit icecc.conf and add a line like this: ```DAEMON="/path/to/your/new/iceccd"```
* Restart iceccd. ```> sudo service iceccd start```

## Set up the default compiler paths for icecc to use.
* The instructions in the link at the beginning describe everything that needs to be done.
* In short, you have to create symlinks to the icecc binary with the same name as the toolchain binaries in android_tools, and adjust your $PATH so that it comes _before_ the directory with the actual binaries, which also needs to be in $PATH. This is the same thing that needs to be done for your regular GCC binaries, the difference is that this is not done automatically for you.
* Get native build env: ``` > icecc --build-native ```
* Edit ~/.bashrc
```
export PATH=</where/you/want/to/install>/bin:</where/you/want/to/install>/install/libexec/icecc/bin:$PATH
export ICECC_VERSION=</where/your/env/perhaps gcc49>.tar.gz
```

## Add arm toolchain
```
export ICECC_VERSION=</where/your/env/perhaps gcc48>.tar.gz,$ICECCPATH/arm-linux-androideabi-gcc.tar.gz=arm-linux-androideabi
```

# Set up clang for chromium linux
* Make clang env: ```> /usr/lib/icecc/icecc-create-env --clang /home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/clang /home/dshwang/thirdparty/icecream/compilerwrapper/compilerwrapper```
* export env before compiling.
```
export ICECC_VERSION=$ICECCPATH/clang.tar.gz
export PATH=/home/dshwang/chromium/icecc/bin:$PATH:<your chromium src>/third_party/llvm-build/Release+Asserts/bin
```
* Create symbolic link of clang
```
> cd /home/dshwang/chromium/icecc/bin
> ln -s </where/you/want/to/install>/bin/icecc clang
> ln -s </where/you/want/to/install>/bin/icecc clang++
```
* Add GYP_DEFINE
```
export GYP_DEFINES=$GYP_DEFINES' clang_use_chrome_plugins=0 make_clang_dir=/home/dshwang/chromium/icecc linux_use_bundled_binutils=0 linux_use_debug_fission=0'
```

## my build script
* I don't change `.bashrc` because the script set the env.
 * build + gyp : `> ./buildClang.sh gyp`
 * incremental build : `> ./buildClang.sh`
```
export GYP_GENERATOR_FLAGS="output_dir=out_clang"
export GYP_DEFINES='clang_use_chrome_plugins=0 make_clang_dir=/home/dshwang/chromium/icecc linux_use_bundled_binutils=0 linux_use_debug_fission=0'
export ICECC_VERSION=/home/dshwang/chromium/icecc/chromium-clang.tar.gz
export PATH=/home/dshwang/chromium/icecc/bin:$PATH:/home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin
if [[ $1 == "gyp" ]]; then
./build/gyp_chromium
fi
ninja -C out_clang/Release -j 80 chrome
```

## perf comparison
* gcc vs clang to compile chromium from scratch.
 * Haswell i7 with 32GB memory.
 * 100 node icecc cluster
* clang (9m34s) vs gcc (11m10s)
 * caveat: clang prints out tons of warning logs. If not, it would be more faster.
 * clang debug build takes 11m40s without gyp
```
clang
real	9m34.485s
user	49m39.868s
sys	6m36.096s

gcc
real	11m10.051s
user	50m0.824s
sys	8m14.068s
```

## cease false positive warnings
 also recommend setting the environment variable ICECC_CLANG_REMOTE_CPP to true, which will make Icecream run the C preprocessor on the remote nodes and only pre-process the #include directives locally. Without this, you’d get a lot of false positive warnings from Clang, because it would only see the files with expanded macros and report that, for example, you are using unnecessary double parenthesis.
```
$ export ICECC_CLANG_REMOTE_CPP=1
```

# Set up the arm cross-compilation gcc for chromium Android
* Make android env: ``` > icecc-create-env --gcc <your src>/third_party/android_tools/ndk/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64/bin/arm-linux-androideabi-gcc <your src>/third_party/android_tools/ndk/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64/bin/arm-linux-androideabi-g++```
* Edit ~/.bashrc
```
export ICECC_VERSION=/home/dshwang/chromium/icecc/arm-linux-androideabi-gcc.tar.gz
export PATH=/home/dshwang/chromium/icecc/bin:$PATH:<your src>/third_party/android_tools/ndk/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64/bin
```
* Create symbolic link of android toolchain
```
> cd /home/dshwang/chromium/icecc/bin # it's up to you.
// android build system uses *-strip and etc.
> for f in <chromium src>/third_party/android_tools/ndk/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64/bin/*; do ln -s $f; done;
> ln -s `which icecc` arm-linux-androideabi-gcc
> ln -s `which icecc` arm-linux-androideabi-g++
```
* Add GYP_DEFINE
```
export GYP_DEFINES=$GYP_DEFINES' android_toolchain=/home/dshwang/chromium/icecc/bin/'
```

## my android build script for chromium.
* I don't change `.bashrc` because the script set the env.
```
export GYP_GENERATOR_FLAGS="output_dir=out_android"
export GYP_DEFINES='OS=android target_arch=arm component=static_library fastbuild=1'
export GYP_DEFINES=$GYP_DEFINES' linux_use_bundled_binutils=0 clang=0 host_clang=0 linux_use_debug_fission=0'
export GYP_DEFINES=$GYP_DEFINES' android_toolchain=/home/dshwang/chromium/icecc/bin/'
export ICECC_VERSION=$ICECC_VERSION,/home/dshwang/chromium/icecc/arm-linux-androideabi-gcc.tar.gz=arm-linux-androideabi
export PATH=/home/dshwang/chromium/icecc/bin:$PATH:/home/dshwang/chromium/src/third_party/android_tools/ndk/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64/bin
if [[ $1 == "gyp" ]]; then
  . build/android/envsetup.sh
  gclient runhooks
fi
ninja -C out_android/Release -j80 content_shell_apk chrome_public_apk
```

# Set up clang for chromium Android
* This configuration uses clang as host and arm-linux-androideabi-gcc as target.
* So require both clang and Android gcc env setup above.

## my android build script for chromium.
* for gyp
```
export GYP_GENERATOR_FLAGS="output_dir=out_android"
export GYP_DEFINES='OS=android target_arch=arm component=static_library fastbuild=1'
export GYP_DEFINES=$GYP_DEFINES' linux_use_bundled_binutils=0 linux_use_debug_fission=0 clang_use_chrome_plugins=0 make_clang_dir=/home/dshwang/chromium/icecc'
export GYP_DEFINES=$GYP_DEFINES' android_toolchain=/home/dshwang/chromium/icecc/bin/'
export PATH=$PATH:/home/dshwang/chromium/src/third_party/android_tools/ndk/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64/bin
. build/android/envsetup.sh
gclient runhooks
```
* for build
```
export NO_NACL_GOMA=true
#clang
export ICECC_VERSION=/home/dshwang/chromium/icecc/chromium-clang.tar.gz
export PATH=/home/dshwang/chromium/icecc/bin:$PATH:/home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin
#android
export ICECC_VERSION=$ICECC_VERSION,/home/dshwang/chromium/icecc/arm-linux-androideabi-gcc.tar.gz=arm-linux-androideabi
export PATH=$PATH:/home/dshwang/chromium/src/third_party/android_tools/ndk/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64/bin
export ICECC_CLANG_REMOTE_CPP=1
ninja -C out_android/Release -j80 content_shell_apk chrome_public_apk
```

# Trouble shooting
## exception 23
* this means that your machine makes wrong toolchain.
```
ICECC[24079] 13:52:14: compiler did not start - compiled on 10.237.72.78
ICECC[24079] 13:52:14: got exception 23 (10.237.72.78) 
```

 * A1: purge stupid hardening-wrapper (which wastes my 2 days) `sudo apt-get purge hardening-wrapper hardening-includes`
 * A2: purge clang and all gcc and then reinstall only minimal gcc

## __builtin_ia32 AVX512 issue
* problem: you encounter following errors
```
/home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/../lib/clang/3.8.0/include/avx512fintrin.h:1170:20: error: use of undeclared identifier '__builtin_ia32_subsd_round'; did you mean '__builtin_ia32_subsd_mask'?
  return (__m128d) __builtin_ia32_subsd_round ((__v2df) __A,
                   ^
/home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/../lib/clang/3.8.0/include/avx512fintrin.h:1141:19: note: '__builtin_ia32_subsd_mask' declared here
  return (__m128) __builtin_ia32_subss_round ((__v4sf) __A,
                  ^
fatal error: too many errors emitted, stopping now [-ferror-limit=]
20 errors generated.
ICECC[29093] 22:51:51: Compiled on 10.237.72.196
[47/14298] CXX obj/third_party/skia/src/core/skia.SkRemote.o
```

* Reason
 * linux changes avx512 intrinsics name from _mask to _round
 * it might belong to linux-vdso.so.1, which is out of scope for icecc
 * clang applied it in http://reviews.llvm.org/D15284
 * but the client with old kernel don't know _round suffix, so fail to compile

* Solution
 * Fortunately(?), chromium doesn't use avx512;;;;
 * make clang environment without avx512.
```
> cd src/third_party/llvm-build/Release+Asserts/lib/clang/3.8.0/include
> vi immintrin.h
go to 66 line
remove #include <avx512***.h>

> /usr/lib/icecc/icecc-create-env --clang /home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/clang /home/dshwang/thirdparty/icecream/compilerwrapper/compilerwrapper
```

## __builtin_ia32 PKU issue
* problem: you encounter following errors
```
/home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/../lib/clang/3.9.0/include/pkuintrin.h:43:10: error: use of undeclared identifier '__builtin_ia32_wrpkru'
  return __builtin_ia32_wrpkru(val);
         ^
```

* reason : http://reviews.llvm.org/D15837

* solution
```
> vi src/third_party/llvm-build/Release+Asserts/lib/clang/3.8.0/include/immintrin.h
remove #include <pkuintrin.h>
```


## __builtin_ia32 ia32 intrinsic issue
* problem: you encounter following errors
```
In file included from /home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/../lib/clang/3.9.0/include/x86intrin.h:27:
/home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/../lib/clang/3.9.0/include/ia32intrin.h:35:10: error: use of undeclared identifier '__builtin_ia32_readeflags_u64'
  return __builtin_ia32_readeflags_u64();
         ^
```

* reason : http://llvm.org/viewvc/llvm-project?view=revision&revision=256686

* solution
```
> vi src/third_party/llvm-build/Release+Asserts/lib/clang/3.8.0/include/x86intrin.h
remove #include <ia32intrin.h>
```
# Reference
* [Using icecream in heterogeneous environments](https://github.com/icecc/icecream/#cross-compiling-for-multiple-targets-in-the-same-environment-using-icecream)
* [rakuco's script](https://gist.github.com/rakuco/96164b42db3e4600d384)
```
# Put this in ~/.zshrc, ~/.bashrc or whatever. It assumes you have android_tools checked out.
# Double-check if the paths are correct.
function cr-setup-android-toolchain()
{
    if [ "`basename $PWD`" != "src" ]; then
        echo "Make sure you're at src/."
        return
    fi
 
    local chromium_toolchain_path="$PWD/third_party/android_tools/ndk/toolchains/x86-4.6/prebuilt/linux-x86_64/bin"
    local toolchain_binary_prefix="i686-linux-android"
    local toolchain_root="$PWD/icecc-android"
    local toolchain_android_path="$toolchain_root/ia32/android_toolchain"
 
    # Set up our own |android_toolchain| and the icecc symlinks there.
    mkdir -p $toolchain_android_path
    pushd -q $toolchain_android_path
    for f in $chromium_toolchain_path/*; do
        ln -sf $f
    done
    ln -sf `which icecc` "$toolchain_binary_prefix-gcc"
    ln -sf `which icecc` "$toolchain_binary_prefix-g++"
    popd -q
 
    # Create native environment tarballs.
    local envname=`icecc-create-env --gcc /usr/bin/gcc /usr/bin/g++ 5>&1 2>/dev/null | tail -n 1`
    mv $envname $toolchain_root/native-toolchain.tar.gz
    envname=`icecc-create-env --gcc $chromium_toolchain_path/${toolchain_binary_prefix}-gcc $chromium_toolchain_path/${toolchain_binary_prefix}-g++ 5>&1 2>/dev/null | tail -n 1`
    mv $envname $toolchain_android_path/toolchain.tar.gz
 
    export ICECC_VERSION=$toolchain_root/native-toolchain.tar.gz,$toolchain_android_path/toolchain.tar.gz=$toolchain_binary_prefix
    export PATH=$toolchain_android_path:$chromium_toolchain_path:$PATH
 
    echo "Done. Remember to pass -Dtarget_arch=ia32 -Dandroid_toolchain=${toolchain_android_path} to gyp_xwalk"
}
```

# clang on icecc
* [clang dev](http://llvm.org/apt/)
* [ubuntu bug for icecc with clang](https://github.com/icecc/icecream/issues/58)
* [Nico's answer distcc + clang](https://groups.google.com/a/chromium.org/forum/#!topic/clang/WR07rBBzGuk)
* [Martina's doc](http://mkollaro.github.io/2015/05/08/compiling-chromium-with-clang-and-icecc/)

# Reference
* [icecc wiki](https://github.com/icecc/icecream#cross-compiling-for-multiple-targets-in-the-same-environment-using-icecream)
* [icecc android fork](https://github.com/ragner/icecream/wiki/Android-build)