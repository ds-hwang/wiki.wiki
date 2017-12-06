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

# GPU process relaunch
## Display ResourceProvider
* Creation
```
#0 0x040ce26128cc base::debug::StackTrace::StackTrace()
#1 0x040ce327ec05 cc::ResourceProvider::ResourceProvider()
#2 0x040ce37f97c0 viz::Display::InitializeRenderer()
#3 0x040ce37f96ca viz::Display::Initialize()
#4 0x040ce380dea5 viz::DirectLayerTreeFrameSink::BindToClient()
#5 0x040ce324503b cc::LayerTreeHostImpl::InitializeRenderer()
#6 0x040ce32bc1f8 cc::SingleThreadProxy::SetLayerTreeFrameSink()
#7 0x040ce32b2d3a cc::LayerTreeHost::SetLayerTreeFrameSink()
#8 0x040ce37d6722 ui::Compositor::SetLayerTreeFrameSink()
#9 0x040ce1396ec4 content::GpuProcessTransportFactory::EstablishedGpuChannel()
#10 0x040ce1398c5b _ZN4base8internal13FunctorTraitsIMN7content26GpuProcessTransportFactoryEFvNS_7WeakPtrIN2ui10CompositorEEEbi13scoped_refptrIN3gpu14GpuChannelHostEEEvE6InvokeIRKNS4_IS3_EEJRKS7_RKbRKiSB_EEEvSD_OT_DpOT0_
#11 0x040ce1398ba7 _ZN4base8internal7InvokerINS0_9BindStateIMN7content26GpuProcessTransportFactoryEFvNS_7WeakPtrIN2ui10CompositorEEEbi13scoped_refptrIN3gpu14GpuChannelHostEEEJNS5_IS4_EES8_biEEEFvSC_EE3RunEPNS0_13BindStateBaseEOSC_
#12 0x040ce10d0ebd content::BrowserGpuChannelHostFactory::GpuChannelEstablished()
#13 0x040ce10d0c4e content::BrowserGpuChannelHostFactory::EstablishRequest::FinishOnMain()
#14 0x040ce26a535a base::debug::TaskAnnotator::RunTask()
#15 0x040ce262dd5e base::MessageLoop::RunTask()
#16 0x040ce262e12b base::MessageLoop::DeferOrRunPendingTask()
#17 0x040ce262e584 base::MessageLoop::DoWork()
#18 0x040ce262fcd9 base::MessagePumpLibevent::Run()
#19 0x040ce2651246 base::RunLoop::Run()
#20 0x040ce22ed663 ChromeBrowserMainParts::MainMessageLoopRun()
#21 0x040ce0fa2e04 content::BrowserMainLoop::RunMainMessageLoopParts()
#22 0x040ce0fa5672 content::BrowserMainRunnerImpl::Run()
#23 0x040ce0f9e7fc content::BrowserMain()
#24 0x040ce22c0f46 content::ContentMainRunnerImpl::Run()
#25 0x040ce22e2ecd service_manager::Main()
#26 0x040ce22bfef1 content::ContentMain()
#27 0x040ce0990b6c ChromeMain
#28 0x74eb425bf816 __libc_start_main
#29 0x040ce09909d9 _start
```

* Destruct
```
#1 0x08980d325e28 cc::ResourceProvider::~ResourceProvider()
#2 0x08980d32662e cc::ResourceProvider::~ResourceProvider()
#3 0x08980d8a0452 viz::Display::~Display()
#4 0x08980d8a04fe viz::Display::~Display()
#5 0x08980b43dca8 content::GpuProcessTransportFactory::EstablishedGpuChannel()
...
```

* recreation
```
#1 0x040ce327ec05 cc::ResourceProvider::ResourceProvider()
#2 0x040ce37f97c0 viz::Display::InitializeRenderer()
#3 0x040ce37f96ca viz::Display::Initialize()
#4 0x040ce380dea5 viz::DirectLayerTreeFrameSink::BindToClient()
#5 0x040ce324503b cc::LayerTreeHostImpl::InitializeRenderer()
#6 0x040ce32bc1f8 cc::SingleThreadProxy::SetLayerTreeFrameSink()
#7 0x040ce32b2d3a cc::LayerTreeHost::SetLayerTreeFrameSink()
#8 0x040ce37d6722 ui::Compositor::SetLayerTreeFrameSink()
#9 0x040ce1396ec4 content::GpuProcessTransportFactory::EstablishedGpuChannel()
```

## compositor ResourceProvider
* Creation
```
#0 0x040ce26128cc base::debug::StackTrace::StackTrace()
#1 0x040ce327ec05 cc::ResourceProvider::ResourceProvider()
#2 0x040ce32450c5 cc::LayerTreeHostImpl::InitializeRenderer()
#3 0x040ce32bc1f8 cc::SingleThreadProxy::SetLayerTreeFrameSink()
#4 0x040ce32b2d3a cc::LayerTreeHost::SetLayerTreeFrameSink()
#5 0x040ce37d6722 ui::Compositor::SetLayerTreeFrameSink()
#6 0x040ce1396ec4 content::GpuProcessTransportFactory::EstablishedGpuChannel()
#7 0x040ce1398c5b void base::internal::FunctorTraits<void (content::GpuProcessTransportFactory::*)(base::WeakPtr<ui::Compositor>, bool, int, scoped_refptr<gpu::GpuChannelHost>), void>
#8 0x040ce1398ba7 base::internal::Invoker<base::internal::BindState<void (content::GpuProcessTransportFactory::*)(base::WeakPtr<ui::Compositor>, bool, int, scoped_refptr<gpu::GpuChannelHost>)
#9 0x040ce10d0ebd content::BrowserGpuChannelHostFactory::GpuChannelEstablished()
#10 0x040ce10d0c4e content::BrowserGpuChannelHostFactory::EstablishRequest::FinishOnMain()
#11 0x040ce26a535a base::debug::TaskAnnotator::RunTask()
#12 0x040ce262dd5e base::MessageLoop::RunTask()
#13 0x040ce262e12b base::MessageLoop::DeferOrRunPendingTask()
#14 0x040ce262e584 base::MessageLoop::DoWork()
#15 0x040ce262fcd9 base::MessagePumpLibevent::Run()
#16 0x040ce2651246 base::RunLoop::Run()
#17 0x040ce22ed663 ChromeBrowserMainParts::MainMessageLoopRun()
#18 0x040ce0fa2e04 content::BrowserMainLoop::RunMainMessageLoopParts()
#19 0x040ce0fa5672 content::BrowserMainRunnerImpl::Run()
#20 0x040ce0f9e7fc content::BrowserMain()
#21 0x040ce22c0f46 content::ContentMainRunnerImpl::Run()
#22 0x040ce22e2ecd service_manager::Main()
#23 0x040ce22bfef1 content::ContentMain()
#24 0x040ce0990b6c ChromeMain
#25 0x74eb425bf816 __libc_start_main
#26 0x040ce09909d9 _start
```

* Destruct
```
#1 0x040ce327ee28 cc::ResourceProvider::~ResourceProvider()
#2 0x040ce327f62e cc::ResourceProvider::~ResourceProvider()
#3 0x040ce3244ec3 cc::LayerTreeHostImpl::ReleaseLayerTreeFrameSink()
#4 0x040ce324502e cc::LayerTreeHostImpl::InitializeRenderer() 
#5 0x040ce32bc1f8 cc::SingleThreadProxy::SetLayerTreeFrameSink()
#6 0x040ce32b2d3a cc::LayerTreeHost::SetLayerTreeFrameSink()
#7 0x040ce37d6722 ui::Compositor::SetLayerTreeFrameSink()
#8 0x040ce1396ec4 content::GpuProcessTransportFactory::EstablishedGpuChannel()
...
```

* Recreation
```
#1 0x040ce327ec05 cc::ResourceProvider::ResourceProvider()
#2 0x040ce32450c5 cc::LayerTreeHostImpl::InitializeRenderer()
#3 0x040ce32bc1f8 cc::SingleThreadProxy::SetLayerTreeFrameSink()
#4 0x040ce32b2d3a cc::LayerTreeHost::SetLayerTreeFrameSink()
#5 0x040ce37d6722 ui::Compositor::SetLayerTreeFrameSink()
#6 0x040ce1396ec4 content::GpuProcessTransportFactory::EstablishedGpuChannel()
...
```

## Display BuffferQueue
* Creation
```
#1 0x08980d8ad09f viz::BufferQueue::BufferQueue()
#2 0x08980b43fef0 content::GpuSurfacelessBrowserCompositorOutputSurface::GpuSurfacelessBrowserCompositorOutputSurface()
#3 0x08980b43d7f3 content::GpuProcessTransportFactory::EstablishedGpuChannel()
#4 0x08980b43fc5b void base::internal::FunctorTraits<void (content::GpuProcessTransportFactory::*)(base::WeakPtr<ui::Compositor>, bool, int, scoped_refptr<gpu::GpuChannelHost>), void>
#5 0x08980b43fba7 base::internal::Invoker<base::internal::BindState<void (content::GpuProcessTransportFactory::*)(base::WeakPtr<ui::Compositor>, bool, int, scoped_refptr<gpu::GpuChannelHost>)
#6 0x08980b177ebd content::BrowserGpuChannelHostFactory::GpuChannelEstablished()
#7 0x08980b177c4e content::BrowserGpuChannelHostFactory::EstablishRequest::FinishOnMain()
#8 0x08980c74c35a base::debug::TaskAnnotator::RunTask()
#9 0x08980c6d4d5e base::MessageLoop::RunTask()
#10 0x08980c6d512b base::MessageLoop::DeferOrRunPendingTask()
#11 0x08980c6d5584 base::MessageLoop::DoWork()
#12 0x08980c6d6cd9 base::MessagePumpLibevent::Run()
#13 0x08980c6f8246 base::RunLoop::Run()
#14 0x08980c394663 ChromeBrowserMainParts::MainMessageLoopRun()
#15 0x08980b049e04 content::BrowserMainLoop::RunMainMessageLoopParts()
#16 0x08980b04c672 content::BrowserMainRunnerImpl::Run()
#17 0x08980b0457fc content::BrowserMain()
#18 0x08980c367f46 content::ContentMainRunnerImpl::Run()
#19 0x08980c389ecd service_manager::Main()
#20 0x08980c366ef1 content::ContentMain()
#21 0x08980aa37b6c ChromeMain
#22 0x7c35db97d816 __libc_start_main
#23 0x08980aa379d9 _start
```

* Recreation
```
#1 0x08980d8ad09f viz::BufferQueue::BufferQueue()
#2 0x08980b43fef0 content::GpuSurfacelessBrowserCompositorOutputSurface::GpuSurfacelessBrowserCompositorOutputSurface()
#3 0x08980b43d7f3 content::GpuProcessTransportFactory::EstablishedGpuChannel()
...
```

* Destruct
```
#1 0x08980d8ad189 viz::BufferQueue::~BufferQueue()
#2 0x08980d8ad4de viz::BufferQueue::~BufferQueue()
#3 0x08980b43ffe1 content::GpuSurfacelessBrowserCompositorOutputSurface::~GpuSurfacelessBrowserCompositorOutputSurface()
#4 0x08980d8a048c viz::Display::~Display()
#5 0x08980d8a04fe viz::Display::~Display()
#6 0x08980b43dca8 content::GpuProcessTransportFactory::EstablishedGpuChannel()
...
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