# chromium egl not compatible with apitrace
* following crash
```
src(touchevent)> apitrace trace --api egl ./out/Release/content_shell --use-gl=egl --in-process-gpu
apitrace: loaded
apitrace: loaded
apitrace: redirecting dlopen("libGLESv2.so.2", 0x1)
apitrace: redirecting dlopen("libEGL.so.1", 0x1)
apitrace: tracing to /home/dshwang/workspace/chromium/blink/src/content_shell.2.trace
libEGL warning: failed to create a pipe screen for i965
```

* crash similar to nested apitrace
```
samples(master)> apitrace trace apitrace replay sample.trace 
apitrace: loaded
apitrace: loaded
libEGL warning: failed to create a pipe screen for i965
apitrace: tracing to /media/dshwang/ExtHDD/exthdd/practices/egl/samples/eglretrace.2.trace
error: unavailable function glXGetProcAddressARB
```

 * tizen fail
```
sh-4.1# ./apitrace/apitrace trace --api egl ./xwalk/xwalk ./aquarium/aquarium.html --no-sandbox --in-process-gpu --temp-profile
apitrace: loaded
[0515/060508:INFO:gpu_info_collector_x11.cc(80)] NVCtrl extension does not exist.
apitrace: redirecting dlopen("libEGL.so.1", 0x1)
apitrace: tracing to /opt/home/developer/xwalk.10.trace
apitrace: redirecting dlopen("libGLESv2.so", 0x1)
[0515/060508:ERROR:appcore_context.cc(105)] Failed to get the package: [0515/060508:ERROR:device_capabilities_storage_tizen.cc(78)] Failed to read SD card status
PVR:(Warning): PVR2DEnumerateDevices: display device name too long, truncating [142, /pvr2dinit.c]
[0515/060509:WARNING:proxy_service.cc(890)] PAC support disabled because there is no system implementation
apitrace: loaded
apitrace: redirecting dlopen("libGLESv2.so", 0x1)
[0515/060509:ERROR:renderer_main.cc(227)] Running without renderer sandbox
apitrace: warning: _gl_param_size: unknown GLenum 0x9135
apitrace: warning: _gl_param_size: unknown GLenum 0x9135
warning: ignoring call to unavailable function glGenBuffersARB
warning: ignoring call to unavailable function glGenBuffersARB
warning: ignoring call to unavailable function glGenFramebuffersEXT
warning: ignoring call to unavailable function glGenRenderbuffersEXT
warning: ignoring call to unavailable function glGenRenderbuffersEXT
warning: ignoring call to unavailable function glGenFramebuffersEXT
[0515/060509:FATAL:gles2_cmd_decoder.cc(2052)] Check failed: id_ != 0u (0 vs. 0)
apitrace: loaded
[0100/000000:FATAL:ipc_channel_posix.cc(284)] Denying attempt to reuse initial IPC channel for 
```

* tizen success
```
sh-4.1# ./apitrace/apitrace trace --api egl ./apitrace/sample
apitrace: loaded
apitrace: tracing to /opt/home/developer/sample.3.trace
apitrace: redirecting dlopen("libGLESv2.so", 0x1)
PVR:(Warning): PVR2DEnumerateDevices: display device name too long, truncating [142, /pvr2dinit.c]
apitrace: redirecting dlopen("libGLESv2.so", 0x1)
shader info: Success.
```