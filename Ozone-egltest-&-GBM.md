# Overview
* egltest ozone platform is right choice to test gpu based ozone in Ubuntu

# Build
* there are two choices; embedded and chromeos. but embedded is not maintained very well. I stick with chromeos
```
export GYP_GENERATOR_FLAGS="output_dir=out_ozone_cros"
export GYP_DEFINES=' use_ozone=1 chromeos=1 ozone_platform_gbm=1 ozone_auto_platforms=1 ozone_platform_ozonex=1'
./build/gyp_chromium
ninja -C out_ozone_cros/Release content_shell chrome app_shell eglplatform_shim_x11
```

# Run
```
./out_embedded/Release/content_shell --ozone-platform=egltest
./app_shell --ozone-platform=gbm --load-apps=/home/root/remote/thirdparty/chrome-app-samples/samples/io2012-presentation/ --enable-native-gpu-memory-buffers --no-sandbox
```

# Initialization
* `OzonePlatform::InitializeFor(UI|GPU)()` calls `PlatformObject<OzonePlatform>::Create()`, and it calles `CreateOzonePlatform(Egltest|Test|Dri|Gbm)()` according to your `--ozone-platform` choice.

* Browser Process
```
#1 0x7f5f42f0e46a ui::OzonePlatform::CreateInstance()
#2 0x7f5f42f0e769 ui::OzonePlatform::InitializeForUI()
#3 0x7f5f48b01990 aura::Env::Init()
#4 0x7f5f4734b8ba content::BrowserMainLoop::InitializeToolkit()
#5 0x7f5f4734ec6f content::BrowserMainRunnerImpl::Initialize()
#6 0x00000044de58 ShellBrowserMain()
#7 0x0000004456f5 content::ShellMainDelegate::RunProcess()
#8 0x7f5f472d95dc content::RunNamedProcessTypeMain()
#9 0x7f5f472d973a content::ContentMainRunnerImpl::Run()
#10 0x7f5f472d7b41 content::ContentMain()
#11 0x000000444cba main
```

* GPU Process
```
#1 0x7fc34131446a ui::OzonePlatform::CreateInstance()
#2 0x7fc3413147a9 ui::OzonePlatform::InitializeForGPU()
#3 0x7fc3451bf319 gfx::InitializeStaticGLBindings()
#4 0x7fc3451c03c4 gfx::GLSurface::InitializeOneOffImplementation()
#5 0x7fc3451c059b gfx::GLSurface::InitializeOneOff()
#6 0x7fc345c28009 content::GpuMain()
#7 0x7fc3456df5ee content::RunNamedProcessTypeMain()
#8 0x7fc3456df73a content::ContentMainRunnerImpl::Run()
#9 0x7fc3456ddb41 content::ContentMain()
#10 0x000000444cba main
```

* shim implementation is in `eglplatform_shim_xeleven.cc`

# Window creation and GLSurfaceOzoneEGL and SurfaceOzoneEGL
* Window creation in Browser process
```
#1 0x7f22bdcd42a1 ui::(anonymous namespace)::EgltestWindow::EgltestWindow()
#2 0x7f22bdcd4380 ui::(anonymous namespace)::OzonePlatformEgltest::CreatePlatformWindow()
#3 0x7f22c38b49a0 aura::WindowTreeHostOzone::WindowTreeHostOzone()
#4 0x7f22c38b4a31 aura::WindowTreeHost::Create()
#5 0x0000004ef3e9 wm::WMTestHelper::WMTestHelper()
#6 0x000000453b8b content::Shell::PlatformInitialize()
#7 0x00000044d325 content::Shell::Initialize()
#8 0x00000047433b content::ShellBrowserMainParts::PreMainMessageLoopRun()
#9 0x7f22c20ed752 content::BrowserMainLoop::PreMainMessageLoopRun()
#10 0x7f22c23cbcff content::StartupTaskRunner::RunAllTasksNow()
#11 0x7f22c20f3900 content::BrowserMainLoop::CreateStartupTasks()
#12 0x7f22c20f4cec content::BrowserMainRunnerImpl::Initialize()
#13 0x00000044de58 ShellBrowserMain()
#14 0x0000004456f5 content::ShellMainDelegate::RunProcess()
#15 0x7f22c207f5dc content::RunNamedProcessTypeMain()
#16 0x7f22c207f73a content::ContentMainRunnerImpl::Run()
#17 0x7f22c207db41 content::ContentMain()
#18 0x000000444cba main
```

* GLSurfaceOzoneEGL creation in GPU Process
```
#1 0x7feb7bc9a180 ui::(anonymous namespace)::SurfaceFactoryEgltest::CreateEGLSurfaceForWidget()
#2 0x7feb7fb28b3a gfx::GLSurface::CreateViewGLSurface() in gl_surface_ozone.cc
#3 0x7feb8056629b content::ImageTransportSurface::CreateNativeSurface()
#4 0x7feb8056564d content::ImageTransportSurface::CreateSurface()
#5 0x7feb80560981 content::GpuCommandBufferStub::OnInitialize()
#6 0x7feb80561c9f content::GpuCommandBufferStub::OnMessageReceived()
#7 0x7feb805770ef content::MessageRouter::RouteMessage()
#8 0x7feb80558d03 content::GpuChannel::HandleMessage()
#9 0x7feb81f317e7 base::debug::TaskAnnotator::RunTask()
#10 0x7feb81f5bb87 base::MessageLoop::RunTask()
#11 0x7feb81f5bec1 base::MessageLoop::DeferOrRunPendingTask()
#12 0x7feb81f5c24a base::MessageLoop::DoWork()
#13 0x7feb81f5c949 base::MessagePumpDefault::Run()
#14 0x7feb81f77688 base::RunLoop::Run()
#15 0x7feb81f58845 base::MessageLoop::Run()
#16 0x7feb8058eabb content::GpuMain()
#17 0x7feb800455ee content::RunNamedProcessTypeMain()
#18 0x7feb8004573a content::ContentMainRunnerImpl::Run()
#19 0x7feb80043b41 content::ContentMain()
#20 0x000000444cba main
```

# Gbm buffer
## default buffer
```
#1 0x7f190c3e3d24 ui::GbmBuffer::CreateBuffer()
#2 0x7f190c3e5583 ui::(anonymous namespace)::GbmBufferGenerator::Create()
#3 0x7f190c3db31c ui::ScreenManager::ModesetDisplayController()
#4 0x7f190c3dbd51 ui::ScreenManager::ConfigureDisplayController()
#5 0x7f190c3d2246 ui::ForceInitializationOfPrimaryDisplay()
#6 0x7f190c3e5a30 ui::(anonymous namespace)::OzonePlatformGbm::InitializeGPU()
#7 0x7f190a865996 gfx::InitializeStaticGLBindings()
#8 0x7f190a866944 gfx::GLSurface::InitializeOneOffImplementation()
#9 0x7f190a866b06 gfx::GLSurface::InitializeOneOff()
#10 0x7f19109de183 content::GpuMain()
#11 0x7f19104e9776 content::RunNamedProcessTypeMain()
#12 0x7f19104e98ba content::ContentMainRunnerImpl::Run()
#13 0x7f19104e7e41 content::ContentMain()
#14 0x0000004541aa main
```

## GbmPixmap
* 3 usages
 * see who call `GbmSurfaceFactory::CreateNativePixmap()`; `VaapiDrmPicture::Initialize()`, `GLSurfaceOzoneSurfacelessSurfaceImpl::CreatePixmaps()`, `GpuMemoryBufferFactoryOzoneNativeBuffer::CreateGpuMemoryBuffer()`

# GpuMemoryBuffer
## GpuMemoryBuffer creation
* Render process: 
```
#3 send (ChildProcessHostMsg_SyncAllocateGpuMemoryBuffer) to Brpwser process
#4 0x7f58f58f70e0 content::ChildGpuMemoryBufferManager::AllocateGpuMemoryBuffer()
#5 0x7f58f6d3369d cc::ResourceProvider::ScopedWriteLockGpuMemoryBuffer::GetGpuMemoryBuffer()
#6 0x7f58f6d0d25f cc::OneCopyTileTaskWorkerPool::PlaybackAndScheduleCopyOnWorkerThread()
#7 0x7f58f6d0d544 cc::(anonymous namespace)::RasterBufferImpl::Playback()
#8 0x7f58f6d4fe29 cc::(anonymous namespace)::RasterTaskImpl::RunOnWorkerThread()
#9 0x7f58f6d496ca cc::TaskGraphRunner::RunTaskWithLockAcquired()
#10 0x7f58f6d4a4e8 cc::TaskGraphRunner::Run()
#11 0x7f58f76e002d base::DelegateSimpleThread::Run()
#12 0x7f58f76dffb1 base::SimpleThread::ThreadMain()
#13 0x7f58f76dba1a base::(anonymous namespace)::ThreadFunc()
#14 0x7f58f11950a5 start_thread
```

* Browser process: 
```
### gpu memory: send(GpuMsg_CreateGpuMemoryBuffer) to gpu process
#0 GpuProcessHost::CreateGpuMemoryBuffer()
#1 BrowserGpuChannelHostFactory::CreateGpuMemoryBuffer()
### shared memory
#1 0x7f04d28e0452 content::GpuMemoryBufferImplSharedMemory::AllocateForChildProcess()
// if shared memory, Browser process creates GpuMemoryBuffer in #1. Otherwise, toss to GPU Process
#2 0x7f04d24dcb88 content::BrowserGpuMemoryBufferManager::AllocateGpuMemoryBufferForChildProcess()
#3 0x7f04d263736c content::RenderMessageFilter::OnAllocateGpuMemoryBuffer()
#4 0x7f04d263c2dc content::RenderMessageFilter::OnMessageReceived()
#5 0x7f04d237bf9f content::BrowserMessageFilter::Internal::OnMessageReceived()
#6 0x7f04d3cf430e IPC::(anonymous namespace)::TryFiltersImpl()
#7 0x7f04d3ce8a9b IPC::ChannelProxy::Context::TryFilters()
#8 0x7f04d3ce8c11 IPC::ChannelProxy::Context::OnMessageReceived()
#9 0x7f04c9fc2530 IPC::ChannelMojo::OnMessageReceived()
#10 0x7f04c9fc7123 IPC::internal::MessagePipeReader::OnMessageReceived()
#11 0x7f04c9fc721c IPC::internal::MessagePipeReader::ReadAvailableMessages()
#12 0x7f04c9fc728b IPC::internal::MessagePipeReader::ReadMessagesThenWait()
#13 0x7f04c9fc0b07 IPC::internal::AsyncHandleWaiter::InvokeCallback()
#14 0x7f04c9fc0cdc IPC::internal::AsyncHandleWaiter::Context::DidProcessIOEvent()
#15 0x7f04d44e59d9 base::MessagePumpLibevent::DidProcessIOEvent()
#16 0x7f04d44e5c3e base::MessagePumpLibevent::OnLibeventNotification()
#17 0x7f04d4599c23 event_base_loop
#18 0x7f04d44e48f2 base::MessagePumpLibevent::Run()
#19 0x7f04d45282a7 base::MessageLoop::RunHandler()
#20 0x7f04d4545c98 base::RunLoop::Run()
#21 0x7f04d4524205 base::MessageLoop::Run()
#22 0x7f04d2401f25 content::BrowserThreadImpl::IOThreadRun()
#23 0x7f04d240203b content::BrowserThreadImpl::Run()
#24 0x7f04d456b690 base::Thread::ThreadMain()
#25 0x7f04d4565a1a base::(anonymous namespace)::ThreadFunc()
#26 0x7f04ce01f0a5 start_thread
```

* (Optional) GPU process: create GpuMemoryBuffer backed gpu memory
```
### Android
SurfaceTexture::Create()
GpuMemoryBufferFactorySurfaceTexture::CreateGpuMemoryBuffer()
### GBM
#1 0x7fc39c63621e ui::GbmMapPixmapIntel::Initialize()
#2 0x7fc39c636801 ui::GbmMapPixmapIntel::CreatePixmap()
#3 0x7fc39c633aa1 ui::GbmSurfaceFactory::CreateNativePixmap()
#4 0x7fc39a77569f ui::GpuMemoryBufferFactoryOzoneNativeBuffer::CreateGpuMemoryBuffer()
#5 0x7fc3a1bffe16 content::GpuMemoryBufferFactoryOzoneNativeBuffer::CreateGpuMemoryBuffer()
####
# in IO thread(!?)
#6 0x7fc3a1bf5e28 content::(anonymous namespace)::GpuChannelManagerMessageFilter::OnMessageReceived()
#7 0x7fc3a31df55e IPC::(anonymous namespace)::TryFiltersImpl()
#8 0x7fc3a31df7ef IPC::MessageFilterRouter::TryFilters()
#9 0x7fc3a31d3c6b IPC::ChannelProxy::Context::TryFilters()
#10 0x7fc3a31dc889 IPC::SyncChannel::SyncContext::OnMessageReceived()
#11 0x7fc3a31d544d IPC::internal::ChannelReader::DispatchInputData()
#12 0x7fc3a31d596b IPC::internal::ChannelReader::ProcessIncomingMessages()
#13 0x7fc3a31d1d62 IPC::ChannelPosix::OnFileCanReadWithoutBlocking()
#14 0x7fc3a3a9f598 base::MessagePumpLibevent::FileDescriptorWatcher::OnFileCanReadWithoutBlocking()
#15 0x7fc3a3a9f7ae base::MessagePumpLibevent::OnLibeventNotification()
#16 0x7fc3a3b5b153 event_base_loop
#17 0x7fc3a3a9e3b9 base::MessagePumpLibevent::Run()
#18 0x7fc3a3adefe7 base::MessageLoop::RunHandler()
#19 0x7fc3a3b02e88 base::RunLoop::Run()
#20 0x7fc3a3adb0d5 base::MessageLoop::Run()
#21 0x7fc3a3b2a2f6 base::Thread::ThreadMain()
#22 0x7fc3a3b2490a base::(anonymous namespace)::ThreadFunc()
#23 0x7fc39d328234 <unknown>
#24 0x7fc39ca54e6d clone
```

* Render process: create GpuMemoryBuffer by handle
```
### GBM
GpuMemoryBufferImplOzoneNativeBuffer::GpuMemoryBufferImplOzoneNativeBuffer()
// need to get pixmap by handle
GpuMemoryBufferImplOzoneNativeBuffer::CreateFromHandle()
### Android
GpuMemoryBufferImplSurfaceTexture::GpuMemoryBufferImplSurfaceTexture()
GpuMemoryBufferImplSurfaceTexture::CreateFromHandle() :ANativeWindow* SurfaceTextureManager::AcquireNativeWidgetForSurfaceTexture(handle.id);
### shared memory
#1 0x7f58f5a565c7 content::GpuMemoryBufferImplSharedMemory::GpuMemoryBufferImplSharedMemory()
#2 0x7f58f5a56a2e content::GpuMemoryBufferImplSharedMemory::CreateFromHandle()
####
#3 0x7f58f5a55f38 content::GpuMemoryBufferImpl::CreateFromHandle()
#4 0x7f58f58f70e0 content::ChildGpuMemoryBufferManager::AllocateGpuMemoryBuffer()
#5 0x7f58f6d3369d cc::ResourceProvider::ScopedWriteLockGpuMemoryBuffer::GetGpuMemoryBuffer()
#6 0x7f58f6d0d25f cc::OneCopyTileTaskWorkerPool::PlaybackAndScheduleCopyOnWorkerThread()
#7 0x7f58f6d0d544 cc::(anonymous namespace)::RasterBufferImpl::Playback()
...
```

## GLImage
* Render process
```
// Send(GpuCommandBufferMsg_CreateImage) to GPU Process
#1 0x7f017c7cff39 content::CommandBufferProxyImpl::CreateImage()
#2 0x7f0173df90c3 gpu::gles2::GLES2Implementation::CreateImageCHROMIUMHelper()
#3 0x7f017dac0ffe cc::ResourceProvider::ScopedWriteLockGpuMemoryBuffer::~ScopedWriteLockGpuMemoryBuffer()
#4 0x7f017da9abd7 cc::OneCopyTileTaskWorkerPool::IssueCopyOperations()
#5 0x7f017da9b024 cc::OneCopyTileTaskWorkerPool::AdvanceLastIssuedCopyTo()
#6 0x7f017da9b139 cc::OneCopyTileTaskWorkerPool::AdvanceLastFlushedCopyTo()
#7 0x7f017e3f9f3a base::debug::TaskAnnotator::RunTask()
#8 0x7f017e4295aa base::MessageLoop::RunTask()
#9 0x7f017e4298f1 base::MessageLoop::DeferOrRunPendingTask()
#10 0x7f017e429c6a base::MessageLoop::DoWork()
#11 0x7f017e42c474 base::MessagePumpDefault::Run()
#12 0x7f017e42b2a7 base::MessageLoop::RunHandler()
#13 0x7f017e448c98 base::RunLoop::Run()
#14 0x7f017e427205 base::MessageLoop::Run()
#15 0x7f017e46e599 base::Thread::ThreadMain()
#16 0x7f017e468a1a base::(anonymous namespace)::ThreadFunc()
#17 0x7f0177f220a5 start_thread
```

* GPU Process
```
### Android
GLImageSurfaceTexture::Initialize(SurfaceTexture* surface_texture)
GpuMemoryBufferFactorySurfaceTexture::CreateImageForGpuMemoryBuffer()
### GBM
GLImageOzoneNativePixmapDmaBuf::Initialize(NativePixmap* pixmap, gfx::GpuMemoryBuffer::Format format)
ui::GpuMemoryBufferFactoryOzoneNativeBuffer::CreateImageForPixmap()
ui::GpuMemoryBufferFactoryOzoneNativeBuffer::CreateImageForGpuMemoryBuffer()
content::GpuMemoryBufferFactoryOzoneNativeBuffer::CreateImageForGpuMemoryBuffer()
### shared memory
#1 0x7fe562138d61 gfx::GLImageMemory::Initialize()
#2 0x7fe56213a18f gfx::GLImageSharedMemory::Initialize()
#2 GpuMemoryBufferFactorySharedMemory::CreateImageForGpuMemoryBuffer(handle)
####
#3 0x7fe562bd608f content::GpuChannel::CreateImageForGpuMemoryBuffer()
#4 0x7fe562be06f2 content::GpuCommandBufferStub::OnCreateImage()
#5 0x7fe562be5ad5 content::GpuCommandBufferStub::OnMessageReceived()
#6 0x7fe562bfd412 content::MessageRouter::RouteMessage()
...
#25 0x0000004456ca main
```

# Delete
## GLImage
* render process: send GpuCommandBufferMsg_DestroyImage msg
```
#1 0x7f1004e89a0f content::CommandBufferProxyImpl::DestroyImage()
#2 0x7f0ffdcbc310 cc::ResourceProvider::DeleteResourceInternal()
#3 0x7f0ffdcbce6e cc::ResourceProvider::DeleteResource()
#4 0x7f0ffdcc4fb7 cc::ScopedResource::Free()
#5 0x7f0ffdcc4fe9 cc::ScopedResource::~ScopedResource()
#6 0x7f0ffdcafd22 cc::ResourcePool::ReduceResourceUsage()
#7 0x7f0ffdc8a4fe cc::OneCopyTileTaskWorkerPool::ScheduleTasks()
#8 0x7f0ffdcd5da0 cc::TileManager::ScheduleTasks()
#9 0x7f0ffdcd35f1 cc::TileManager::PrepareTiles()
#10 0x7f0ffdd045da cc::LayerTreeHostImpl::PrepareTiles()
#11 0x7f0ffdd2f115 cc::ThreadProxy::ScheduledActionPrepareTiles()
#12 0x7f0ffdce7755 cc::Scheduler::ProcessScheduledActions()
#13 0x7f0ffdce84fb cc::Scheduler::OnBeginImplFrameDeadline()
#14 0x7f1006d663ca base::debug::TaskAnnotator::RunTask()
#15 0x7f1006d923aa base::MessageLoop::RunTask()
#16 0x7f1006d926c1 base::MessageLoop::DeferOrRunPendingTask()
#17 0x7f1006d92a1a base::MessageLoop::DoWork()
#18 0x7f1006d951b4 base::MessagePumpDefault::Run()
#19 0x7f1006d93fe7 base::MessageLoop::RunHandler()
#20 0x7f1006db7e88 base::RunLoop::Run()
#21 0x7f1006d900d5 base::MessageLoop::Run()
#22 0x7f1006ddf2f6 base::Thread::ThreadMain()
#23 0x7f1006dd990a base::(anonymous namespace)::ThreadFunc()
#24 0x7f10005dd234 <unknown>
#25 0x7f0fffd09e6d clone
```

* gpu process: receive GpuCommandBufferMsg_DestroyImage msg
```
#1 0x7fc026d49a27 ui::(anonymous namespace)::GLImageOzoneNativePixmapDmaBuf::Destroy()
#2 0x7fc0282ea1fb gpu::gles2::ImageManager::RemoveImage()
#3 0x7fc02e1cd7db content::GpuCommandBufferStub::OnDestroyImage()
#4 0x7fc02e1d3607 content::GpuCommandBufferStub::OnMessageReceived()
#5 0x7fc02e1ecb32 content::MessageRouter::RouteMessage()
#6 0x7fc02e1c9756 content::GpuChannel::HandleMessage()
#7 0x7fc0300853ca base::debug::TaskAnnotator::RunTask()
#8 0x7fc0300b13aa base::MessageLoop::RunTask()
#9 0x7fc0300b16c1 base::MessageLoop::DeferOrRunPendingTask()
#10 0x7fc0300b1a1a base::MessageLoop::DoWork()
#11 0x7fc0300b41b4 base::MessagePumpDefault::Run()
#12 0x7fc0300b2fe7 base::MessageLoop::RunHandler()
#13 0x7fc0300d6e88 base::RunLoop::Run()
#14 0x7fc0300af0d5 base::MessageLoop::Run()
#15 0x7fc02e2042f5 content::GpuMain()
#16 0x7fc02dc2e5cc content::RunNamedProcessTypeMain()
#17 0x7fc02dc2e6e5 content::ContentMainRunnerImpl::Run()
#18 0x7fc02dc2ce11 content::ContentMain()
#19 0x00000045566a main
```


## GpuMemoryBuffer
* render process: send ChildProcessHostMsg_DeletedGpuMemoryBuffer msg to browser process
```
#1 0x7f1966ce592f content::(anonymous namespace)::DeletedGpuMemoryBuffer()
#2 0x7f1966e438cb content::GpuMemoryBufferImpl::~GpuMemoryBufferImpl()
#3 0x7f1967025729 content::GpuMemoryBufferImplOzoneGbmIntel::~GpuMemoryBufferImplOzoneGbmIntel()
#4 0x7f195fc634c5 cc::ResourceProvider::DeleteResourceInternal()
#5 0x7f195fc63e6e cc::ResourceProvider::DeleteResource()
#6 0x7f195fc6bfb7 cc::ScopedResource::Free()
#7 0x7f195fc6bfe9 cc::ScopedResource::~ScopedResource()
#8 0x7f195fc56d22 cc::ResourcePool::ReduceResourceUsage()
#9 0x7f195fc314fe cc::OneCopyTileTaskWorkerPool::ScheduleTasks()
#10 0x7f195fc7cda0 cc::TileManager::ScheduleTasks()
#11 0x7f195fc7a5f1 cc::TileManager::PrepareTiles()
#12 0x7f195fcab5da cc::LayerTreeHostImpl::PrepareTiles()
#13 0x7f195fcac82c cc::LayerTreeHostImpl::CommitComplete()
#14 0x7f195fcd8c0a cc::ThreadProxy::ScheduledActionCommit()
#15 0x7f195fc8e6bc cc::Scheduler::ProcessScheduledActions()
#16 0x7f195fc8eb99 cc::Scheduler::NotifyReadyToCommit()
#17 0x7f195fcd8036 cc::ThreadProxy::ReadyToFinalizeTextureUpdates()
#18 0x7f1968d0d3ca base::debug::TaskAnnotator::RunTask()
#19 0x7f1968d393aa base::MessageLoop::RunTask()
#20 0x7f1968d396c1 base::MessageLoop::DeferOrRunPendingTask()
#21 0x7f1968d39a1a base::MessageLoop::DoWork()
#22 0x7f1968d3c1b4 base::MessagePumpDefault::Run()
#23 0x7f1968d3afe7 base::MessageLoop::RunHandler()
#24 0x7f1968d5ee88 base::RunLoop::Run()
#25 0x7f1968d370d5 base::MessageLoop::Run()
#26 0x7f1968d862f6 base::Thread::ThreadMain()
#27 0x7f1968d8090a base::(anonymous namespace)::ThreadFunc()
#28 0x7f1962584234 <unknown>
#29 0x7f1961cb0e6d clone
```

* browser process: receive ChildProcessHostMsg_DeletedGpuMemoryBuffer msg
```
# send GpuMsg_DestroyGpuMemoryBuffer to gpu process in io thread
#1 GpuProcessHost::DestroyGpuMemoryBuffer
#2 BrowserGpuChannelHostFactory::DestroyGpuMemoryBufferOnIO
# Bind(BrowserGpuChannelHostFactory::DestroyGpuMemoryBufferOnIO)
#1 0x7fc731300bf8 content::BrowserGpuChannelHostFactory::DestroyGpuMemoryBuffer()
#2 0x7fc731307111 content::BrowserGpuMemoryBufferManager::ChildProcessDeletedGpuMemoryBuffer()
#3 0x7fc73146bbf7 content::RenderMessageFilter::OnDeletedGpuMemoryBuffer()
#4 0x7fc73147072c content::RenderMessageFilter::OnMessageReceived()
#5 0x7fc7311986fc content::BrowserMessageFilter::Internal::OnMessageReceived()
#6 0x7fc732d1b55e IPC::(anonymous namespace)::TryFiltersImpl()
#7 0x7fc732d0fc6b IPC::ChannelProxy::Context::TryFilters()
#8 0x7fc732d0fde1 IPC::ChannelProxy::Context::OnMessageReceived()
#9 0x7fc732d1144d IPC::internal::ChannelReader::DispatchInputData()
#10 0x7fc732d1196b IPC::internal::ChannelReader::ProcessIncomingMessages()
#11 0x7fc732d0dd62 IPC::ChannelPosix::OnFileCanReadWithoutBlocking()
#12 0x7fc7335db598 base::MessagePumpLibevent::FileDescriptorWatcher::OnFileCanReadWithoutBlocking()
#13 0x7fc7335db7ae base::MessagePumpLibevent::OnLibeventNotification()
#14 0x7fc733697153 event_base_loop
#15 0x7fc7335da462 base::MessagePumpLibevent::Run()
#16 0x7fc73361afe7 base::MessageLoop::RunHandler()
#17 0x7fc73363ee88 base::RunLoop::Run()
#18 0x7fc7336170d5 base::MessageLoop::Run()
#19 0x7fc731224065 content::BrowserThreadImpl::IOThreadRun()
#20 0x7fc73122417b content::BrowserThreadImpl::Run()
#21 0x7fc7336663f0 base::Thread::ThreadMain()
#22 0x7fc73366090a base::(anonymous namespace)::ThreadFunc()
#23 0x7fc72ce64234 <unknown>
#24 0x7fc72c590e6d clone
```

* gpu process: receive GpuMsg_DestroyGpuMemoryBuffer msg
```
#1 0x7fc02e1ca618 content::GpuChannelManager::DestroyGpuMemoryBuffer()
#2 0x7fc02e1ca734 content::GpuChannelManager::OnDestroyGpuMemoryBuffer()
#3 0x7fc02e1cb224 content::GpuChannelManager::OnMessageReceived()
#4 0x7fc02e201dc1 content::GpuChildThread::OnControlMessageReceived()
#5 0x7fc02e060790 content::ChildThreadImpl::OnMessageReceived()
#6 0x7fc02f7a6593 IPC::ChannelProxy::Context::OnDispatchMessage()
#7 0x7fc0300853ca base::debug::TaskAnnotator::RunTask()
#8 0x7fc0300b13aa base::MessageLoop::RunTask()
#9 0x7fc0300b16c1 base::MessageLoop::DeferOrRunPendingTask()
#10 0x7fc0300b1a1a base::MessageLoop::DoWork()
#11 0x7fc0300b41b4 base::MessagePumpDefault::Run()
#12 0x7fc0300b2fe7 base::MessageLoop::RunHandler()
#13 0x7fc0300d6e88 base::RunLoop::Run()
#14 0x7fc0300af0d5 base::MessageLoop::Run()
#15 0x7fc02e2042f5 content::GpuMain()
#16 0x7fc02dc2e5cc content::RunNamedProcessTypeMain()
#17 0x7fc02dc2e6e5 content::ContentMainRunnerImpl::Run()
#18 0x7fc02dc2ce11 content::ContentMain()
#19 0x00000045566a main

// FIXME: why it's executed in IO thread?
// Delete pixmap in the map in IO thread.
#1 0x7fe8115c8354 ui::GpuMemoryBufferFactoryOzoneNativeBuffer::DestroyGpuMemoryBuffer()
#2 0x7fe81a9043ca base::debug::TaskAnnotator::RunTask()
#3 0x7fe81a9303aa base::MessageLoop::RunTask()
#4 0x7fe81a9306c1 base::MessageLoop::DeferOrRunPendingTask()
#5 0x7fe81a930a1a base::MessageLoop::DoWork()
#6 0x7fe81a8f1360 base::MessagePumpLibevent::Run()
#7 0x7fe81a931fe7 base::MessageLoop::RunHandler()
#8 0x7fe81a955e88 base::RunLoop::Run()
#9 0x7fe81a92e0d5 base::MessageLoop::Run()
#10 0x7fe81a97d2f6 base::Thread::ThreadMain()
#11 0x7fe81a97790a base::(anonymous namespace)::ThreadFunc()
#12 0x7fe81417b234 <unknown>
#13 0x7fe8138a7e6d clone
```

# ozone-use-surfaceless
## Creation of GPUMemoryBuffer
* UI thread in browser process
```
#1 0x7fac61427cf5 content::BrowserGpuMemoryBufferManager::AllocateGpuMemoryBufferCommon()
#2 0x7fac61428151 content::BrowserGpuMemoryBufferManager::AllocateGpuMemoryBufferForScanout()
#3 0x7fac6198acf4 content::BufferQueue::GetNextSurface()
#4 0x7fac6198af19 content::BufferQueue::BindFramebuffer()
#5 0x7fac61996940 content::GpuSurfacelessBrowserCompositorOutputSurface::BindFramebuffer()
#6 0x7fac5a59d8a5 cc::GLRenderer::BindFramebufferToOutputSurface()
#7 0x7fac5a59135b cc::DirectRenderer::UseRenderPass()
#8 0x7fac5a595c62 cc::DirectRenderer::DrawRenderPass()
#9 0x7fac5a596848 cc::DirectRenderer::DrawFrame()
#10 0x7fac5a8b0284 cc::Display::Draw()
#11 0x7fac5a8b0795 cc::OnscreenDisplayClient::Draw()
#12 0x7fac636f06ca base::debug::TaskAnnotator::RunTask()
#13 0x7fac6371c7ba base::MessageLoop::RunTask()
#14 0x7fac6371cad1 base::MessageLoop::DeferOrRunPendingTask()
#15 0x7fac6371ce2a base::MessageLoop::DoWork()
#16 0x7fac636dd650 base::MessagePumpLibevent::Run()
#17 0x7fac6371e3f7 base::MessageLoop::RunHandler()
#18 0x7fac63742248 base::RunLoop::Run()
#19 0x00000045eb19 extensions::ShellBrowserMainParts::MainMessageLoopRun()
#20 0x7fac6131faf4 content::BrowserMainLoop::RunMainMessageLoopParts()
#21 0x7fac61320241 content::BrowserMainRunnerImpl::Run()
#22 0x7fac61318101 content::BrowserMain()
#23 0x7fac6129808c content::RunNamedProcessTypeMain()
#24 0x7fac612981a5 content::ContentMainRunnerImpl::Run()
#25 0x7fac612968d1 content::ContentMain()
#26 0x0000004558da main
```

* IO thread in browser process: Send GpuMsg_CreateGpuMemoryBuffer msg to GPU Process
```
#1 0x7fca4b17693e content::BrowserGpuChannelHostFactory::CreateGpuMemoryBuffer()
#2 0x7fca4b177010 content::BrowserGpuMemoryBufferManager::AllocateGpuMemoryBufferOnIO()
#3 0x7fca4d4406ca base::debug::TaskAnnotator::RunTask()
#4 0x7fca4d46c7ba base::MessageLoop::RunTask()
#5 0x7fca4d46cad1 base::MessageLoop::DeferOrRunPendingTask()
#6 0x7fca4d46ce2a base::MessageLoop::DoWork()
#7 0x7fca4d42d650 base::MessagePumpLibevent::Run()
#8 0x7fca4d46e3f7 base::MessageLoop::RunHandler()
#9 0x7fca4d492248 base::RunLoop::Run()
#10 0x7fca4d46a4e5 base::MessageLoop::Run()
#11 0x7fca4b078485 content::BrowserThreadImpl::IOThreadRun()
#12 0x7fca4b07859b content::BrowserThreadImpl::Run()
#13 0x7fca4d4b9630 base::Thread::ThreadMain()
#14 0x7fca4d4b39bb base::(anonymous namespace)::ThreadFunc()
#15 0x7fca46c90234 <unknown>
#16 0x7fca463bce6d clone
```

## Creation of GPUMemoryBufferImpl
```
# return GpuMemoryBuffer instance for BufferQueue::GetNextSurface()
#1 0x7f54ba9ef917 content::GpuMemoryBufferImplOzoneNativeBuffer::CreateFromHandle()
#2 0x7f54ba9ef570 content::GpuMemoryBufferImpl::CreateFromHandle()
#3 0x7f54ba5ddd46 content::BrowserGpuMemoryBufferManager::GpuMemoryBufferAllocatedOnIO()
#4 0x7f54ba5d98ce content::BrowserGpuChannelHostFactory::OnGpuMemoryBufferCreated()
#5 0x7f54ba5f382e content::GpuProcessHost::OnGpuMemoryBufferCreated()
#6 0x7f54ba5f776b content::GpuProcessHost::OnMessageReceived()
#7 0x7f54ba93bc6d content::ChildProcessHostImpl::OnMessageReceived()
#8 0x7f54bbfcf44d IPC::internal::ChannelReader::DispatchInputData()
...
```

# dri device
## Init
* Browser Process : Send OzoneGpuMsg_AddGraphicsDevice to GPU Process
```
#0 0x7f4e0f4de438 ui::DrmDisplayHostManager::OnAddGraphicsDevice()
#1 0x7f4e0f4de438 ui::DrmDisplayHostManager::ProcessEvent()
#2 0x7f4e0f4e0203 ui::DrmDisplayHostManager::OnDeviceEvent()
#3 0x7f4e0c238b32 ui::DeviceManagerUdev::ScanDevices()
#4 0x7f4e0f4dd253 ui::DrmDisplayHostManager::OnChannelEstablished()
#5 0x7f4e0f4e23a2 ui::DrmGpuPlatformSupportHost::OnChannelEstablished()
#6 0x7f4e1490b06f content::GpuProcessHostUIShim::GpuProcessHostUIShim()
#7 0x7f4e1490b913 content::GpuProcessHostUIShim::Create()
#8 0x7f4e16c804b2 base::debug::TaskAnnotator::RunTask()
...
#22 0x000000456f6a main
```

* GPU Process
```
#0 DrmDeviceManager::AddDrmDevice
#1 DrmGpuPlatformSupport::OnAddGraphicsDevice
```