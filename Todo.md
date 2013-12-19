* chromium egl not compatible with apitrace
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