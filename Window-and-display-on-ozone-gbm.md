* Let's figure out how window and display is initialized and communicate between browsers and gpu.

# Initialization


# page flip and vsync
* page flip
```
#1 0x58fc38f39df7 ui::DrmWindowProxy::SchedulePageFlip()
#2 0x58fc38f3ea9b ui::GbmSurfaceless::SubmitFrame()
#3 0x58fc38f3e999 ui::GbmSurfaceless::SwapCompleted()
#4 0x58fc38f3a547 _ZN4base8internal7InvokerINS0_9BindStateINS_12OnceCallbackIFvN3gfx10SwapResultEEEEJS5_EEEFvvEE7RunOnceEPNS0_13BindStateBaseE
#5 0x58fc3ac1db39 base::debug::TaskAnnotator::RunTask()
#6 0x58fc3ac38ee7 base::MessageLoop::RunTask()
#7 0x58fc3ac396e6 base::MessageLoop::DoWork()
#8 0x58fc3ac3a8aa base::MessagePumpDefault::Run()
#9 0x58fc3ac5bcaa base::RunLoop::Run()
#10 0x58fc3da004a3 content::GpuMain()
#11 0x58fc3a8ff51c content::ContentMainRunnerImpl::Run()
#12 0x58fc3a9218cf service_manager::Main()
#13 0x58fc3a8fe3e1 content::ContentMain()
#14 0x58fc38de75f5 ChromeMain
#15 0x78c4105e3736 __libc_start_main
#16 0x58fc38de7439 _start
```

* vsync
```
#1 0x58fc38f3a123 ui::DrmWindowProxy::GetVSyncParameters()
#2 0x58fc3b94afdd gpu::PassThroughImageTransportSurface::SendVSyncUpdateIfAvailable()
#3 0x58fc3b94a57c gpu::PassThroughImageTransportSurface::StartSwapBuffers()
#4 0x58fc3b94ab6d gpu::PassThroughImageTransportSurface::PostSubBufferAsync()
#5 0x58fc3e09f04e gpu::gles2::GLES2DecoderImpl::HandlePostSubBufferCHROMIUM()
#6 0x58fc3e0b1b67 gpu::gles2::GLES2DecoderImpl::DoCommandsImpl<>()
#7 0x58fc3e07fbd8 gpu::CommandBufferService::Flush()
#8 0x58fc3e1e99f1 gpu::GpuCommandBufferStub::OnAsyncFlush()
#9 0x58fc3e1e97db _ZN3IPC8MessageTI35GpuCommandBufferMsg_AsyncFlush_MetaSt5tupleIJijSt6vectorIN2ui11LatencyInfoESaIS5_EEEEvE8DispatchIN3gpu20GpuCommandBufferStubESC_vMSC_FvijRKS7_EEEbPKNS_7MessageEPT_PT0_PT1_T2_
#10 0x58fc3e1e84d3 gpu::GpuCommandBufferStub::OnMessageReceived()
#11 0x58fc3e1e3d60 gpu::GpuChannel::HandleMessageHelper()
#12 0x58fc3e1dd8fe gpu::GpuChannel::HandleMessage()
#13 0x58fc3e107c90 gpu::Scheduler::RunNextTask()
#14 0x58fc3ac1db39 base::debug::TaskAnnotator::RunTask()
...
```