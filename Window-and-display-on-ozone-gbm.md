* Let's figure out how window and display is initialized and communicate between browsers and gpu.

# Initialization
* browser
```
#1 0x579cec2edc93 ui::DrmWindowHost::Initialize()
#2 0x579cec2f0a89 ui::(anonymous namespace)::OzonePlatformGbm::CreatePlatformWindow()
#3 0x579cef317765 aura::WindowTreeHostPlatform::WindowTreeHostPlatform()
#4 0x579cf0035d4e ash::AshWindowTreeHostPlatform::AshWindowTreeHostPlatform()
#5 0x579cf0035cf6 ash::AshWindowTreeHost::Create()
#6 0x579cf002eb0c ash::WindowTreeHostManager::AddWindowTreeHostForDisplay()
#7 0x579cf002ea5c ash::WindowTreeHostManager::CreatePrimaryHost()
#8 0x579cf005521c ash::Shell::Init()
#9 0x579cf00548bb ash::Shell::CreateInstance()
#10 0x579cf04af66b AshInit::AshInit()
#11 0x579cf0332ac0 ChromeBrowserMainExtraPartsAsh::PreProfileInit()
#12 0x579cedcc415a ChromeBrowserMainParts::PreProfileInit()
#13 0x579cedcc51ed ChromeBrowserMainPartsLinux::PreProfileInit()
#14 0x579ced0fac95 chromeos::ChromeBrowserMainPartsChromeos::PreProfileInit()
#15 0x579cedcc3460 ChromeBrowserMainParts::PreMainMessageLoopRunImpl()
#16 0x579cedcc2dea ChromeBrowserMainParts::PreMainMessageLoopRun()
#17 0x579ced0fa73b chromeos::ChromeBrowserMainPartsChromeos::PreMainMessageLoopRun()
#18 0x579cec857cde content::BrowserMainLoop::PreMainMessageLoopRun()
#19 0x579cecbbec87 content::StartupTaskRunner::RunAllTasksNow()
#20 0x579cec856209 content::BrowserMainLoop::CreateStartupTasks()
#21 0x579cec85a08b content::BrowserMainRunnerImpl::Initialize()
#22 0x579cec853754 content::BrowserMain()
#23 0x579cedc9830c content::ContentMainRunnerImpl::Run()
#24 0x579cedcba6bf service_manager::Main()
#25 0x579cedc971d1 content::ContentMain()
#26 0x579cec1805f5 ChromeMain
#27 0x7fd06bec9736 __libc_start_main
#28 0x579cec180439 _start
```

* Browser send msg
```
#1 0x5c3a3d50abbf ui::DrmGpuPlatformSupportHost::GpuCreateWindow()
#2 0x5c3a3d50e4c1 ui::DrmWindowHost::OnGpuThreadReady()
#3 0x5c3a3d508b21 ui::DrmGpuPlatformSupportHost::OnChannelEstablished()
#4 0x5c3a3f1d6b79 base::debug::TaskAnnotator::RunTask()
#5 0x5c3a3f1f1f27 base::MessageLoop::RunTask()
#6 0x5c3a3f1f2726 base::MessageLoop::DoWork()
#7 0x5c3a3f1f40a9 base::MessagePumpLibevent::Run()
#8 0x5c3a3f214cea base::RunLoop::Run()
#9 0x5c3a3eee4da8 ChromeBrowserMainParts::MainMessageLoopRun()
#10 0x5c3a3da780a4 content::BrowserMainLoop::RunMainMessageLoopParts()
#11 0x5c3a3da7a4d2 content::BrowserMainRunnerImpl::Run()
#12 0x5c3a3da739bc content::BrowserMain()
#13 0x5c3a3eeb855c content::ContentMainRunnerImpl::Run()
#14 0x5c3a3eeda90f service_manager::Main()
#15 0x5c3a3eeb7421 content::ContentMain()
#16 0x5c3a3d3a05f5 ChromeMain
#17 0x7c8875b13736 __libc_start_main
#18 0x5c3a3d3a0439 _start
``` 

* GPU mojo thread
```
#1 0x576241ec5740 ui::DrmThreadMessageProxy::OnCreateWindow()
#2 0x576241ec55b0 _ZN3IPC8MessageTI29OzoneGpuMsg_CreateWindow_MetaSt5tupleIJiEEvE8DispatchIN2ui21DrmThreadMessageProxyES7_vMS7_FviEEEbPKNS_7MessageEPT_PT0_PT1_T2_
#3 0x576241ec53b2 ui::DrmThreadMessageProxy::OnMessageReceived()
#4 0x57624477a8bd IPC::MessageFilterRouter::TryFilters()
#5 0x57624476e27d IPC::ChannelProxy::Context::TryFilters()
#6 0x576244777ce7 IPC::SyncChannel::SyncContext::OnMessageReceived()
#7 0x57624476bd54 IPC::ChannelMojo::OnMessageReceived()
#8 0x576244770d1a IPC::internal::MessagePipeReader::Receive()
#9 0x57624477db8f IPC::mojom::ChannelStubDispatch::Accept()
#10 0x576244781738 mojo::InterfaceEndpointClient::HandleValidatedMessage()
#11 0x5762447738c4 IPC::(anonymous namespace)::ChannelAssociatedGroupController::Accept()
#12 0x5762447809c2 mojo::Connector::ReadSingleMessage()
#13 0x576244781141 mojo::Connector::ReadAllAvailableMessages()
#14 0x576242226c12 mojo::SimpleWatcher::DiscardReadyState()
#15 0x57624477cf74 mojo::SimpleWatcher::OnHandleReady()
#16 0x57624477d1ef mojo::SimpleWatcher::Context::Notify()
#17 0x57624477c511 mojo::SimpleWatcher::Context::CallNotify()
#18 0x5762450365ac mojo::edk::Watch::InvokeCallback()
#19 0x576245033081 mojo::edk::RequestContext::~RequestContext()
#20 0x57624503c387 mojo::edk::NodeChannel::OnChannelMessage()
#21 0x57624503a91e mojo::edk::Channel::OnReadComplete()
#22 0x57624503d4dd mojo::edk::(anonymous namespace)::ChannelPosix::OnFileCanReadWithoutBlocking()
#23 0x576243bcdcc9 base::MessagePumpLibevent::OnLibeventNotification()
#24 0x576243c5827c event_base_loop
#25 0x576243bce013 base::MessagePumpLibevent::Run()
#26 0x576243beec7a base::RunLoop::Run()
#27 0x576243c167fa base::Thread::ThreadMain()
#28 0x576243c1178d base::(anonymous namespace)::ThreadFunc()
#29 0x7bda9f1f62b8 <unknown>
#30 0x7bda9e13bfad clone
```

* GPU drm thread
```
#1 0x566919632b34 ui::DrmWindow::Initialize()
#2 0x56691962a6c5 ui::DrmThread::CreateWindow()
#3 0x56691b317929 base::debug::TaskAnnotator::RunTask()
#4 0x56691b332cd7 base::MessageLoop::RunTask()
#5 0x56691b3334d6 base::MessageLoop::DoWork()
#6 0x56691b334e59 base::MessagePumpLibevent::Run()
#7 0x56691b355a9a base::RunLoop::Run()
#8 0x56691b37d61a base::Thread::ThreadMain()
#9 0x56691b3785ad base::(anonymous namespace)::ThreadFunc()
#10 0x7cfdb079a2b8 <unknown>
#11 0x7cfdaf6dffad clone
```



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