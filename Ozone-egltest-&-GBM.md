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
GbmPixmap::Initialize()
GbmSurfaceFactory::CreateNativePixmap()
ui::GpuMemoryBufferFactoryOzoneNativeBuffer::CreateGpuMemoryBuffer()
content::GpuMemoryBufferFactoryOzoneNativeBuffer::CreateGpuMemoryBuffer()
####
GpuChannelManagerMessageFilter::OnCreateGpuMemoryBuffer()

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
### GBM
ui::GpuMemoryBufferFactoryOzoneNativeBuffer::CreateImageForPixmap()
ui::GpuMemoryBufferFactoryOzoneNativeBuffer::CreateImageForGpuMemoryBuffer()
content::GpuMemoryBufferFactoryOzoneNativeBuffer::CreateImageForGpuMemoryBuffer()
### shared memory
#1 0x7fe562138d61 gfx::GLImageMemory::Initialize()
#2 0x7fe56213a18f gfx::GLImageSharedMemory::Initialize()
####
#3 0x7fe562bd608f content::GpuChannel::CreateImageForGpuMemoryBuffer()
#4 0x7fe562be06f2 content::GpuCommandBufferStub::OnCreateImage()
#5 0x7fe562be5ad5 content::GpuCommandBufferStub::OnMessageReceived()
#6 0x7fe562bfd412 content::MessageRouter::RouteMessage()
#7 0x7fe562bdba06 content::GpuChannel::HandleMessage()
#8 0x7fe5647e4f3a base::debug::TaskAnnotator::RunTask()
#9 0x7fe5648145aa base::MessageLoop::RunTask()
#10 0x7fe5648148f1 base::MessageLoop::DeferOrRunPendingTask()
#11 0x7fe564814c6a base::MessageLoop::DoWork()
#12 0x7fe5647d2689 base::MessagePumpGlib::HandleDispatch()
#13 0x7fe5647d26cd base::(anonymous namespace)::WorkSourceDispatch()
#14 0x7fe55d89cc5d g_main_context_dispatch
#15 0x7fe55d89cf48 <unknown>
#16 0x7fe55d89cffc g_main_context_iteration
#17 0x7fe5647d21ba base::MessagePumpGlib::Run()
#18 0x7fe5648162a7 base::MessageLoop::RunHandler()
#19 0x7fe564833c98 base::RunLoop::Run()
#20 0x7fe564812205 base::MessageLoop::Run()
#21 0x7fe562c14e99 content::GpuMain()
#22 0x7fe56266718c content::RunNamedProcessTypeMain()
#23 0x7fe5626672a5 content::ContentMainRunnerImpl::Run()
#24 0x7fe562666141 content::ContentMain()
#25 0x0000004456ca main
```