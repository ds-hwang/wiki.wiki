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

# Use GN
## Linux
```
export GN_DEFINES='is_component_build=true symbol_level=1 dcheck_always_on=true'
export GN_DEFINES=$GN_DEFINES' enable_nacl=false'
export GN_DEFINES=$GN_DEFINES' use_debug_fission=false linux_use_bundled_binutils=false clang_use_chrome_plugins=false clang_dir="/home/dshwang/chromium/icecc"'
export GN_DEFINES=$GN_DEFINES' google_api_key="???" google_default_client_id="??.com" google_default_client_secret="??"'
echo "GN_DEFINES:"$GN_DEFINES
gn gen out/Release "--args=is_debug=false $GN_DEFINES"
gn gen out/Debug "--args=is_debug=true $GN_DEFINES"
```

## Android
```
export GN_DEFINES='is_component_build=true symbol_level=1 dcheck_always_on=true'
export GN_DEFINES=$GN_DEFINES' enable_nacl=false'
export GN_DEFINES=$GN_DEFINES' target_os="android" android_toolchain="/home/dshwang/chromium/icecc/"'
export GN_DEFINES=$GN_DEFINES' use_debug_fission=false linux_use_bundled_binutils=false clang_use_chrome_plugins=false clang_dir="/home/dshwang/chromium/icecc"'
export GN_DEFINES=$GN_DEFINES' google_api_key="???" google_default_client_id="??.com" google_default_client_secret="??"'
echo "GN_DEFINES:"$GN_DEFINES

# for build tools. e.g. layout tests
#export CHROMIUM_OUT_DIR=out_android
export PATH=$PATH:/home/dshwang/chromium/src/third_party/android_tools/ndk/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64/bin
gn gen out_android/Release "--args=is_debug=false $GN_DEFINES"
gn gen out_android/Debug "--args=is_debug=true $GN_DEFINES"
```

## GN options
```
Possible arguments: host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, is_multi_dll_chrome, custom_toolchain, use_gold, enable_one_click_signin, is_cast_desktop_build, enable_nacl, pkg_config, enable_remoting, enable_mdns, symbol_level, current_cpu, enable_media_router, enable_iterator_debugging, enable_oilpan, target_cpu, is_tsan, is_component_build, use_debug_fission, enable_profiling, enable_wayland_server, use_xkbcommon, enable_full_stack_frames_for_profiling, linux_use_bundled_binutils, is_headless, dont_embed_build_metadata, use_ozone, safe_browsing_mode, enable_app_list, use_custom_libcxx, use_gtk3, use_ash, is_cfi, host_os, enable_background, is_asan, use_glib, use_cups, blink_asserts_off_in_release, use_cfi_diag, debug_devtools, use_ccache, enable_plugins, exclude_unwind_tables, clang_use_chrome_plugins, gold_path, enable_browser_cdms, icu_use_data_file, goma_dir, use_sanitizer_coverage, use_prebuilt_instrumented_libraries, blink_gc_plugin, binutils_path, win_disable_handle_verifier_hooks, is_msan, host_cpu, enable_autofill_dialog, enable_webrtc, is_clang, is_nacl_glibc, use_goma, is_lsan, enable_extensions, mac_views_browser, enable_session_service, enable_video_hole, disable_display, enable_wifi_display, use_aura, is_ubsan_vptr, proprietary_codecs, toolkit_views, enable_debugallocation, is_ubsan, enable_plugin_installation, is_chromecast, current_os, is_syzyasan, host_toolchain, msan_track_origins, use_allocator, enable_nocompile_tests, enable_topchrome_md, is_desktop_linux, android_full_debug, enable_pdf, use_openssl, enable_hangout_services_extension, is_chrome_branded, enable_configuration_policy, use_sysroot, system_libdir, target_sysroot, is_official_build, treat_warnings_as_errors, enable_captive_portal_detection, fieldtrial_testing_like_official_build, use_libfuzzer, enable_supervised_users, dcheck_always_on, is_debug, use_drfuzz, target_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, disable_ftp_support, remoting_enable_cast, media_use_ffmpeg, win_console_app, use_official_google_api_keys, google_default_client_id, rtc_initialize_ffmpeg, rtc_enable_protobuf, build_angle_deqp_tests, host_toolchain, enable_kasko_hang_reports, use_goma, is_cfi, aec_debug_dump, v8_use_snapshot, cld2_table_size, ozone_platform_egltest, rtc_use_lto, use_libpci, use_aura, ozone_platform_gbm, arm_optionally_use_neon, use_low_memory_buffer, ozone_auto_platforms, use_gtk3, build_with_libjingle, run_findbugs, is_headless, enable_extensions, use_libfuzzer, is_cast_desktop_build, blink_gc_plugin, compile_credentials, target_os, enable_browser_cdms, openmax_big_float_fft, is_asan, repack_whitelist, enable_widevine, use_prebuilt_instrumented_libraries, android_keystore_password, rtc_include_tests, enable_remoting_jscompile, enable_ac3_eac3_audio_demuxing, arm_version, emma_coverage, use_errorprone_java_compiler, android_default_version_code, use_base_test_suite, rtc_build_libvpx, enable_full_stack_frames_for_profiling, goma_dir, use_cfi_diag, rtc_have_dbus_glib, findbugs_verbose, enable_incremental_javac, msan_track_origins, toolkit_views, is_lsan, internal_khronos_glcts_tests, enable_remoting, ozone_platform_caca, target_cpu, is_component_ffmpeg, enable_google_now, disable_display, android_sdk_version, is_ubsan_vptr, android_keystore_path, system_libdir, emma_filter, fieldtrial_testing_like_official_build, use_system_libsrtp, use_ccache, use_v4lplugin, use_drfuzz, rtc_jsoncpp_root, chrome_pgo_phase, is_official_build, proprietary_codecs, enable_topchrome_md, debug_devtools, enable_wayland_server, enable_configuration_policy, remoting_enable_cardboard, is_clang, rtc_use_objc_h264, content_shell_version, chrome_public_apk_use_chromium_linker, arm_float_abi, rtc_build_opus, is_debug, android_sdk_root, enable_hevc_demuxing, gold_path, enable_media_router, android_channel, enable_websockets, custom_toolchain, rtc_build_libjpeg, enable_session_service, ozone_platform_cast, treat_warnings_as_errors, rtc_ssl_root, enable_resource_whitelist_generation, disable_incremental_isolated_processes, google_api_key, binutils_path, enable_autofill_dialog, use_libjpeg_turbo, is_chromecast, use_vgem_map, use_custom_libcxx, rtc_build_with_neon, ozone_platform_x11, is_component_build, android_sdk_build_tools_version, enable_plugins, use_ozone, content_shell_product_name, arm_use_neon, enable_hangout_services_extension, enable_mdns, use_pulseaudio, google_default_client_secret, use_system_libjpeg, use_vulcanize, rtc_build_json, enable_pdf, enable_oilpan, use_cups, enable_background, use_system_harfbuzz, enable_nocompile_tests, enable_incremental_dx, target_sysroot, use_openssl, enable_hotwording, rtc_include_ilbc, blimp_package_name, rtc_build_openmax_dl, build_with_mozilla, use_ash, link_pulseaudio, chrome_public_apk_load_library_from_apk, enable_internal_app_remoting_targets, rtc_prefer_fixed_point, ios_use_webrtc, blink_asserts_off_in_release, enable_one_click_signin, use_sysroot, use_system_sqlite, android_full_debug, is_ubsan, rtc_build_expat, enable_iterator_debugging, current_os, enable_nacl, aec_untrusted_delay_for_testing, is_tsan, rtc_build_ssl, enable_video_hole, use_unofficial_version_number, rtc_build_libyuv, mac_views_browser, win_disable_handle_verifier_hooks, media_use_libvpx, enable_webrtc, is_multi_dll_chrome, enable_supervised_users, enable_captive_portal_detection, enable_plugin_installation, ozone_platform_headless, enable_kasko, exclude_unwind_tables, chrome_public_apk_use_relocation_packer, icu_use_data_file, ozone_platform_wayland, current_cpu, host_cpu, use_gold, android_java_ui, is_syzyasan, use_order_profiling, is_desktop_linux, ozone_platform, use_alsa, clang_dir, rtc_enable_data_logging, symbol_level, use_v4l2_codec, android_default_version_name, proguard_verbose, enable_mse_mpeg2ts_stream_parser, safe_browsing_mode, rtc_restrict_logging, use_xkbcommon, dcheck_always_on, enable_profiling, is_msan, enable_bidirectional_stream, use_debug_fission, ozone_platform_ozonex, pkg_config, is_chrome_branded, rtc_enable_android_opensl, root_extra_deps, enable_mojo_media, dont_embed_build_metadata, use_openh264, use_allocator, ffmpeg_branding, enable_wifi_display, disable_file_support, compile_suid_client, rtc_use_h264, use_srtp_boringssl, use_glib, is_nacl_glibc, rtc_include_opus, host_os, use_cras, arm_tune, enable_debugallocation, android_chrome_build_id, rtc_use_openmax_dl, android_keystore_name, use_sanitizer_coverage, enable_app_list, is_openbsd, system_webview_package_name, linux_use_bundled_binutils, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os, exclude_unwind_tables, use_gold, is_lsan, host_cpu, use_cfi_diag, is_multi_dll_chrome, use_allocator, v8_use_snapshot, enable_autofill_dialog, enable_full_stack_frames_for_profiling, dcheck_always_on, enable_configuration_policy, is_debug, enable_media_router, enable_iterator_debugging, use_glib, enable_profiling, use_prebuilt_instrumented_libraries, use_ccache, is_msan, current_os, enable_captive_portal_detection, use_custom_libcxx, is_desktop_linux, enable_supervised_users, enable_session_service, use_cups, enable_mdns, host_toolchain, use_goma, proprietary_codecs, msan_track_origins, enable_one_click_signin, is_headless, use_sanitizer_coverage, enable_plugin_installation, use_debug_fission, enable_pdf, pkg_config, use_aura, enable_topchrome_md, gold_path, enable_wifi_display, is_ubsan, is_chrome_branded, enable_plugins, target_cpu, safe_browsing_mode, enable_webrtc, is_clang, enable_browser_cdms, is_nacl_glibc, use_xkbcommon, enable_background, binutils_path, android_full_debug, enable_app_list, use_drfuzz, enable_extensions, fieldtrial_testing_like_official_build, debug_devtools, is_tsan, is_cfi, enable_video_hole, symbol_level, target_sysroot, enable_wayland_server, use_libfuzzer, treat_warnings_as_errors, is_chromecast, mac_views_browser, is_official_build, enable_remoting, is_syzyasan, use_sysroot, icu_use_data_file, use_gtk3, is_component_build, use_ozone, target_os, disable_display, enable_hangout_services_extension, enable_nacl, goma_dir, use_ash, is_cast_desktop_build, current_cpu, clang_use_chrome_plugins, toolkit_views, is_asan, is_ubsan_vptr, use_openssl, linux_use_bundled_binutils, dont_embed_build_metadata, custom_toolchain, system_libdir, host_os, host_toolchain, is_desktop_linux, host_cpu, target_os, custom_toolchain, target_cpu, is_debug, current_cpu, is_component_build, current_os, is_clang, host_os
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