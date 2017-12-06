# Initialization

* gpu::GpuCommandBufferStub::Initialize()
```
#6 0x0fd67497edd8 gpu::GpuCommandBufferStub::Initialize()
#7 0x0fd67497e66d gpu::GpuCommandBufferStub::Create()
#8 0x0fd67497c385 gpu::GpuChannel::CreateCommandBuffer()
#9 0x0fd674976c9c gpu::GpuChannel::OnCreateCommandBuffer()
#10 0x0fd674976a85 bool IPC::MessageT<GpuChannelMsg_CreateCommandBuffer_Meta, std::tuple<GPUCreateCommandBufferConfig, int, base::SharedMemoryHandle>, std::tuple<bool, gpu::Capabilities> >::Dispatch<gpu::GpuChannel, gpu::GpuChannel, void, void (gpu::GpuChannel::*)(GPUCreateCommandBufferConfig const&, int, base::SharedMemoryHandle, bool*, gpu::Capabilities*)>(IPC::Message const*, gpu::GpuChannel*, gpu::GpuChannel*, void*, void (gpu::GpuChannel::*)(GPUCreateCommandBufferConfig const&, int, base::SharedMemoryHandle, bool*, gpu::Capabilities*))
#11 0x0fd6749767bf gpu::GpuChannel::OnControlMessageReceived()
#12 0x0fd674975815 gpu::GpuChannel::HandleOutOfOrderMessage()
#13 0x0fd673d223ca base::debug::TaskAnnotator::RunTask()
#14 0x0fd673caadce base::MessageLoop::RunTask()
#15 0x0fd673cab19b base::MessageLoop::DeferOrRunPendingTask()
#16 0x0fd673cab5f4 base::MessageLoop::DoWork()
#17 0x0fd673cac58a base::MessagePumpDefault::Run()
#18 0x0fd673cce2b6 base::RunLoop::Run()
#19 0x0fd6766e35c5 content::GpuMain()
#20 0x0fd67393dfb6 content::ContentMainRunnerImpl::Run()
#21 0x0fd67395ff3d service_manager::Main()
#22 0x0fd67393cf61 content::ContentMain()
#23 0x0fd67200db6c ChromeMain
#24 0x7b4efc8fb816 __libc_start_main
#25 0x0fd67200d9d9 _start
```

* onscreen surface creation and ozone gbm
```
#1 0x0fd672143768 ui::GbmSurfaceless::Initialize()
#2 0x0fd67482b73e gl::InitializeGLSurface()
#3 0x0fd672142e92 ui::(anonymous namespace)::GLOzoneEGLGbm::CreateSurfacelessViewGLSurface()
#4 0x0fd674962439 gl::init::CreateSurfacelessViewGLSurface()
#5 0x0fd674988033 gpu::ImageTransportSurface::CreateNativeSurface()
#6 0x0fd67497edd8 gpu::GpuCommandBufferStub::Initialize()
...
#25 0x0fd67200d9d9 _start
```

# Important Callstack
* MakeCurrent()
```
#2 0x0c5eeb8ee7e4 gpu::gles2::GLES2DecoderImpl::MakeCurrent()
#3 0x0c5ee943c24e gpu::GpuCommandBufferStub::OnMessageReceived()
#4 0x0c5ee9431b48 gpu::GpuChannel::HandleMessage()
#5 0x0c5ee94199bd gpu::Scheduler::RunNextTask()
#6 0x0c5ee87de35a base::debug::TaskAnnotator::RunTask()
#7 0x0c5ee8766d5e base::MessageLoop::RunTask()
#8 0x0c5ee876712b base::MessageLoop::DeferOrRunPendingTask()
#9 0x0c5ee8767584 base::MessageLoop::DoWork()
#10 0x0c5ee876851a base::MessagePumpDefault::Run()
#11 0x0c5ee878a246 base::RunLoop::Run()
#12 0x0c5eeb19f5d5 content::GpuMain()
#13 0x0c5ee83f9f46 content::ContentMainRunnerImpl::Run()
#14 0x0c5ee841becd service_manager::Main()
#15 0x0c5ee83f8ef1 content::ContentMain()
#16 0x0c5ee6ac9b6c ChromeMain
#17 0x745964807816 __libc_start_main
#18 0x0c5ee6ac99d9 _start
```

# Tips
## StackTrace in gles2_implemention.cc 
```
diff --git a/gpu/command_buffer/client/BUILD.gn b/gpu/command_buffer/client/BUILD.gn
index 30c6f60..3c32b12 100644
--- a/gpu/command_buffer/client/BUILD.gn
+++ b/gpu/command_buffer/client/BUILD.gn
@@ -5,6 +5,8 @@
 # The files here go into the "gpu" component in a component build (with
 # "command_buffer_client" and "gles2_cmd_helper" just forwarding) and goes into
 # separate static libraries in non-component build.
+import("//build/config/nacl/config.gni")
+
 group("client") {
   if (is_component_build) {
     public_deps = [
@@ -161,6 +163,9 @@ component("gles2_implementation") {
     "//gpu/command_buffer/common:gles2_utils",
     "//ui/gfx/geometry",
   ]
+  if (is_nacl) {
+    defines += [ "NACL_WTF" ]
+  }
 }
 
 # Library emulates GLES2 using command_buffers.
diff --git a/gpu/command_buffer/client/gles2_implementation.cc b/gpu/command_buffer/client/gles2_implementation.cc
index 8cd75fe4..3025e15 100644
--- a/gpu/command_buffer/client/gles2_implementation.cc
+++ b/gpu/command_buffer/client/gles2_implementation.cc
@@ -4490,6 +4490,14 @@ void GLES2Implementation::BindTextureHelper(GLenum target, GLuint texture) {
       changed = true;
       break;
   }
+
+  if (target == GL_FALSE) {
+    LOG(ERROR)<<"WTF GL ERROR :GL_INVALID_ENUM : glBindTexture: target was GL_FALSE";
+#ifndef NACL_WTF
+    base::debug::StackTrace().Print();
+#endif
+  }
+
   // TODO(gman): See note #2 above.
   if (changed) {
     GetIdHandler(SharedIdNamespaces::kTextures)
```