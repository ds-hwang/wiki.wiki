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
* Make clang env: ```> /home/dshwang/thirdparty/icecream/install/bin/icecc-create-env --clang /home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/clang /home/dshwang/thirdparty/icecream/compilerwrapper/compilerwrapper```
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

# Set up gcc for cros simple
* [Building Chromium for Chromium OS (simple chrome)](http://www.chromium.org/chromium-os/how-tos-and-troubleshooting/building-chromium-browser)
* This configuration uses clang as host and x86_64-cros-linux-gnu as target.
* So require both clang and cros gcc env setup above.
* Make cros env: 
```
> icecc-create-env --gcc /home/dshwang/chromium/.cros_cache/chrome-sdk/tarballs/amd64-generic+8772.0.0+target_toolchain/usr/x86_64-pc-linux-gnu/x86_64-cros-linux-gnu/gcc-bin/4.9.x/x86_64-cros-linux-gnu-gcc.real.elf /home/dshwang/chromium/.cros_cache/chrome-sdk/tarballs/amd64-generic+8772.0.0+target_toolchain/usr/x86_64-pc-linux-gnu/x86_64-cros-linux-gnu/gcc-bin/4.9.x/x86_64-cros-linux-gnu-g++.real.elf
```

```
> /home/dshwang/thirdparty/icecream/install/bin/icecc-create-env --clang /home/dshwang/chromium/.cros_cache/chrome-sdk/tarballs/amd64-generic+8774.0.0+target_toolchain/usr/bin/clang-3.9.elf /home/dshwang/thirdparty/icecream/compilerwrapper/compilerwrapper
```

* Edit ~/.bashrc
```
export export ICECC_VERSION=/home/dshwang/chromium/icecc/chromium-clang.tar.gz,/home/dshwang/chromium/icecc/x86_64-cros-linux-gnu.tar.gz=x86_64-cros-linux-gnu
```

# Use GN
## Linux
```
export GN_DEFINES='is_component_build=true symbol_level=1 dcheck_always_on=true'
export GN_DEFINES=$GN_DEFINES' enable_nacl=false treat_warnings_as_errors=false'
export GN_DEFINES=$GN_DEFINES' proprietary_codecs=true ffmpeg_branding="Chrome"'
export GN_DEFINES=$GN_DEFINES' use_debug_fission=false linux_use_bundled_binutils=false clang_use_chrome_plugins=false cc_wrapper="icecc"'
export GN_DEFINES=$GN_DEFINES' google_api_key="???" google_default_client_id="??.com" google_default_client_secret="??"'
echo "GN_DEFINES:"$GN_DEFINES
gn gen out/Release "--args=is_debug=false $GN_DEFINES"
gn gen out/Debug "--args=is_debug=true $GN_DEFINES"
```

## ChromeOS
```
export GN_DEFINES='is_component_build=true symbol_level=1 dcheck_always_on=true'
export GN_DEFINES=$GN_DEFINES' proprietary_codecs=true ffmpeg_branding="Chrome" treat_warnings_as_errors=false'
export GN_DEFINES=$GN_DEFINES' use_debug_fission=false linux_use_bundled_binutils=false clang_use_chrome_plugins=false cc_wrapper="icecc"'
export GN_DEFINES=$GN_DEFINES' google_api_key="???" google_default_client_id="??.com" google_default_client_secret="??"'
export GN_DEFINES=$GN_DEFINES' use_ozone=true current_os="chromeos" ozone_platform_gbm=true ozone_platform_wayland=true ozone_auto_platforms=true ozone_platform_ozonex=true'
export GN_DEFINES=$GN_DEFINES' use_system_minigbm=true use_vgem_map=true'
export GN_DEFINES=$GN_DEFINES' use_sysroot=false'
echo "GN_DEFINES:"$GN_DEFINES
gn gen out_ozone_cros/Release "--args=is_debug=false $GN_DEFINES"
gn gen out_ozone_cros/Debug "--args=is_debug=true $GN_DEFINES"
```

## Android
```
export GN_DEFINES='is_component_build=true symbol_level=1 dcheck_always_on=true'
export GN_DEFINES=$GN_DEFINES' enable_nacl=false proprietary_codecs=true ffmpeg_branding="Chrome" treat_warnings_as_errors=false'
export GN_DEFINES=$GN_DEFINES' target_os="android" cc_wrapper="icecc"'
export GN_DEFINES=$GN_DEFINES' linux_use_bundled_binutils=false clang_use_chrome_plugins=false'
export GN_DEFINES=$GN_DEFINES' google_api_key="???" google_default_client_id="??.com" google_default_client_secret="??"'
export GN_DEFINES=$GN_DEFINES' use_sysroot=false'
export GN_DEFINES=$GN_DEFINES' enable_incremental_javac=true disable_incremental_isolated_processes=true'
echo "GN_DEFINES:"$GN_DEFINES

gn gen out_android/Release "--args=is_debug=false $GN_DEFINES"
gn gen out_android/Debug "--args=is_debug=true $GN_DEFINES"
```

## GN options
```
Possible arguments: aec_debug_dump, aec_untrusted_delay_for_testing,
android_channel, android_chrome_build_id, android_default_version_code,
android_default_version_name, android_full_debug, android_java_ui,
android_keystore_name, android_keystore_password, android_keystore_path,
android_sdk_build_tools_version, android_sdk_root, android_sdk_version,
arm_float_abi, arm_optionally_use_neon, arm_tune, arm_use_neon, arm_version,
binutils_path, blimp_package_name, blink_asserts_off_in_release,
blink_gc_plugin, build_angle_deqp_tests, build_with_libjingle,
build_with_mozilla, chrome_pgo_phase, chrome_public_apk_load_library_from_apk,
chrome_public_apk_use_chromium_linker, chrome_public_apk_use_relocation_packer,
clang_dir, clang_use_chrome_plugins, cld2_table_size, compile_credentials,
compile_suid_client, content_shell_product_name, content_shell_version,
current_cpu, current_os, custom_toolchain, dcheck_always_on, debug_devtools,
disable_display, disable_file_support, disable_ftp_support,
disable_incremental_isolated_processes, dont_embed_build_metadata,
emma_coverage, emma_filter, enable_ac3_eac3_audio_demuxing, enable_app_list,
enable_autofill_dialog, enable_background, enable_bidirectional_stream,
enable_browser_cdms, enable_captive_portal_detection,
enable_configuration_policy, enable_debugallocation, enable_extensions,
enable_full_stack_frames_for_profiling, enable_google_now,
enable_hangout_services_extension, enable_hevc_demuxing, enable_hotwording,
enable_incremental_dx, enable_incremental_javac,
enable_internal_app_remoting_targets, enable_iterator_debugging, enable_kasko,
enable_kasko_hang_reports, enable_mdns, enable_media_router, enable_mojo_media,
enable_mse_mpeg2ts_stream_parser, enable_nacl, enable_nocompile_tests,
enable_oilpan, enable_one_click_signin, enable_pdf, enable_plugin_installation,
enable_plugins, enable_profiling, enable_remoting, enable_remoting_jscompile,
enable_resource_whitelist_generation, enable_session_service,
enable_supervised_users, enable_topchrome_md, enable_video_hole,
enable_wayland_server, enable_webrtc, enable_websockets, enable_widevine,
enable_wifi_display, exclude_unwind_tables, ffmpeg_branding,
fieldtrial_testing_like_official_build, findbugs_verbose, gold_path, goma_dir,
google_api_key, google_default_client_id, google_default_client_secret,
host_cpu, host_os, host_toolchain, icu_use_data_file,
internal_khronos_glcts_tests, ios_use_webrtc, is_asan, is_cast_desktop_build,
is_cfi, is_chrome_branded, is_chromecast, is_clang, is_component_build,
is_component_ffmpeg, is_debug, is_desktop_linux, is_headless, is_lsan, is_msan,
is_multi_dll_chrome, is_nacl_glibc, is_official_build, is_openbsd, is_syzyasan,
is_tsan, is_ubsan, is_ubsan_vptr, link_pulseaudio, linux_use_bundled_binutils,
mac_views_browser, media_use_ffmpeg, media_use_libvpx, msan_track_origins,
openmax_big_float_fft, ozone_auto_platforms, ozone_platform,
ozone_platform_caca, ozone_platform_cast, ozone_platform_egltest,
ozone_platform_gbm, ozone_platform_headless, ozone_platform_ozonex,
ozone_platform_wayland, ozone_platform_x11, pkg_config, proguard_verbose,
proprietary_codecs, remoting_enable_cardboard, remoting_enable_cast,
repack_whitelist, root_extra_deps, rtc_build_expat, rtc_build_json,
rtc_build_libjpeg, rtc_build_libvpx, rtc_build_libyuv, rtc_build_openmax_dl,
rtc_build_opus, rtc_build_ssl, rtc_build_with_neon, rtc_enable_android_opensl,
rtc_enable_data_logging, rtc_enable_protobuf, rtc_have_dbus_glib,
rtc_include_ilbc, rtc_include_opus, rtc_include_tests, rtc_initialize_ffmpeg,
rtc_jsoncpp_root, rtc_prefer_fixed_point, rtc_restrict_logging, rtc_ssl_root,
rtc_use_h264, rtc_use_lto, rtc_use_objc_h264, rtc_use_openmax_dl, run_findbugs,
safe_browsing_mode, symbol_level, system_libdir, system_webview_package_name,
target_cpu, target_os, target_sysroot, toolkit_views, treat_warnings_as_errors,
use_allocator, use_alsa, use_ash, use_aura, use_base_test_suite, use_ccache,
use_cfi_diag, use_cras, use_cups, use_custom_libcxx, use_debug_fission,
use_drfuzz, use_errorprone_java_compiler, use_glib, use_gold, use_goma,
use_gtk3, use_libfuzzer, use_libjpeg_turbo, use_libpci, use_low_memory_buffer,
use_official_google_api_keys, use_openh264, use_openssl, use_order_profiling,
use_ozone, use_prebuilt_instrumented_libraries, use_pulseaudio,
use_sanitizer_coverage, use_srtp_boringssl, use_sysroot, use_system_harfbuzz,
use_system_libjpeg, use_system_libsrtp, use_system_sqlite,
use_unofficial_version_number, use_v4l2_codec, use_v4lplugin, use_vgem_map,
use_vulcanize, use_xkbcommon, v8_use_snapshot, win_console_app,
win_disable_handle_verifier_hooks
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

## error: unknown type name '__m128i' due to gcc
* problem: missing very basic intrinsic such as '__m128i' and '__m128d'
```
In file included from ../../base/message_loop/message_pump_libevent.cc:5:
In file included from ../../base/message_loop/message_pump_libevent.h:11:
In file included from ../../base/observer_list.h:10:
In file included from /usr/lib/gcc/x86_64-linux-gnu/5.2.1/../../../../include/c++/5.2.1/algorithm:62:
In file included from /usr/lib/gcc/x86_64-linux-gnu/5.2.1/../../../../include/c++/5.2.1/bits/stl_algo.h:66:
In file included from /usr/lib/gcc/x86_64-linux-gnu/5.2.1/../../../../include/c++/5.2.1/random:50:
In file included from /usr/lib/gcc/x86_64-linux-gnu/5.2.1/../../../../include/x86_64-linux-gnu/c++/5.2.1/bits/opt_random.h:33:
In file included from /home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/../lib/clang/3.9.0/include/x86intrin.h:29:
In file included from /home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/../lib/clang/3.9.0/include/immintrin.h:41:
/home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/../lib/clang/3.9.0/include/avxintrin.h:780:48: error: use of undeclared identifier '__v2df'
  return (__m128d)__builtin_ia32_vpermilvarpd((__v2df)__a, (__v2di)__c);
                                               ^
/home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/../lib/clang/3.9.0/include/avxintrin.h:819:51: error: use of undeclared identifier '__v4df'
  return (__m256d)__builtin_ia32_vpermilvarpd256((__v4df)__a, (__v4di)__c);
                                                  ^
/home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/../lib/clang/3.9.0/include/avxintrin.h:872:31: error: unknown type name '__m128i'; did you mean '__m128'?
_mm_permutevar_ps(__m128 __a, __m128i __c)
                              ^
/home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/../lib/clang/3.9.0/include/xmmintrin.h:31:15: note: '__m128' declared here
typedef float __m128 __attribute__((__vector_size__(16)));
              ^
fatal error: too many errors emitted, stopping now [-ferror-limit=]
```

* solution
```
> vi src/third_party/llvm-build/Release+Asserts/lib/clang/3.9.0/include/xmmintrin.h
- #if defined(__SSE2__) && !__building_module(_Builtin_intrinsics)
+ #if defined(__SSE2__)
```

# mwaitxintrin.h:42:25: error: cannot initialize a parameter of type 'void *'
* problem
```
/home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/../lib/clang/3.9.0/include/mwaitxintrin.h:42:25: error: cannot initialize a parameter of type 'void *' with an lvalue of type 'unsigned int'
  __builtin_ia32_mwaitx(__extensions, __hints, __clock);
```

* solution
```
in x86intrin.h
remove '#include <mwaitxintrin.h>'
```

# undeclared identifier '__builtin_ia32_cvttss2si'
* problem
```
/home/dshwang/chromium/src/third_party/llvm-build/Release+Asserts/bin/../lib/clang/4.0.0/include/xmmintrin.h:1353:10: error: use of undeclared identifier '__builtin_ia32_cvttss2si'; did you mean '__builtin_ia32_cvtss2si'?
  return __builtin_ia32_cvttss2si((__v4sf)__a);
         ^
```

* solution: no solution.... use the last working clang :(
 * ask your boss to buy 48 core Xeon workstation...
```
> vi tools/clang/scripts/update.py
-CLANG_REVISION = '278861'
+CLANG_REVISION = '274369'

> python tools/clang/scripts/update.py
```

* I prevent chromium from updating clang :(
```
git remote update --prune
git rebase origin/master
git rebase-update
export REV=`grep CLANG_REVISION tools/clang/scripts/update.py | head -1 | sed "s/'//g" | sed "s/CLANG_REVISION = //g"`
export SUB_REV=`grep CLANG_SUB_REVISION tools/clang/scripts/update.py | head -1 | sed "s/CLANG_SUB_REVISION=//g"`
echo $REV-$SUB_REV > third_party/llvm-build/cr_build_revision
gclient sync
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