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

# Try to fix
* crash stacktrace
```
dri2InvalidateDrawable() at dri_util.c:609 0x7fffcd331d10	
intel_viewport() at intel_context.c:301 0x7fffcd295ad1	
_glViewport() at glproc.hpp:6,729 0x7ffff7970100	
glViewport() at egltrace.cpp:17,300 0x7ffff79d4ce4	
gltrace::setContext() at gltrace_state.cpp:171 0x7ffff7b09c18	
eglMakeCurrent() at egltrace.cpp:14,883 0x7ffff79ccbc2	
gfx::EGLApiBase::eglMakeCurrentFn() at gl_bindings_autogen_egl.cc:813 0x7fffef738b11	
gfx::GLContextEGL::MakeCurrent() at gl_context_egl.cc:108 0x7fffef72cd0a	
gfx::GLSurfaceEGL::InitializeOneOff() at gl_surface_egl.cc:199 0x7fffef72e132	
gfx::GLSurface::InitializeOneOffInternal() at gl_surface_x11.cc:69 0x7fffef6f719d	
gfx::GLSurface::InitializeOneOff() at gl_surface.cc:58 0x7fffef6f4254	
content::GpuChildThread::GpuChildThread() at gpu_child_thread.cc:70 0x7fffed1a4c62	
content::InProcessGpuThread::Init() at in_process_gpu_thread.cc:26 0x7fffed1a81d8	
base::Thread::ThreadMain() at thread.cc:218 0x7ffff5a9507a	
base::() at platform_thread_posix.cc:80 0x7ffff5a8186d	
start_thread() at pthread_create.c:311 0x7fffeb410f6e	
clone() at clone.S:113 0x7fffeb13b9cd	
```
