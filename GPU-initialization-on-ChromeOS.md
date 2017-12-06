# Stack Trace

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