# resource transfer
## child to parent
* child
```
 cc::ResourceProvider::PrepareSendToParent()
 cc::DelegatingRenderer::DrawFrame()
 cc::LayerTreeHostImpl::DrawLayers()
 cc::ThreadProxy::DrawSwapReadbackInternal()
 cc::ThreadProxy::ScheduledActionDrawAndSwapIfPossible()
 cc::Scheduler::DrawAndSwapIfPossible()
 cc::Scheduler::ProcessScheduledActions()
 cc::Scheduler::OnBeginImplFrameDeadline()
 base::MessageLoop::RunTask()
 base::MessageLoop::DeferOrRunPendingTask()
 base::MessageLoop::DoWork()
 base::MessagePumpDefault::Run()
 base::MessageLoop::RunHandler()
 base::RunLoop::Run()
 base::MessageLoop::Run()
 base::Thread::ThreadMain()
 base::(anonymous namespace)::ThreadFunc()
 start_thread
 clone
```
* parent
```
 cc::ResourceProvider::ReceiveFromChild()
 cc::DelegatedRendererLayerImpl::SetFrameData()
 cc::DelegatedRendererLayer::PushPropertiesTo()
 cc::TreeSynchronizer::PushPropertiesInternal<>()
 cc::TreeSynchronizer::PushPropertiesInternal<>()
 cc::TreeSynchronizer::PushPropertiesInternal<>()
 cc::TreeSynchronizer::PushPropertiesInternal<>()
 cc::TreeSynchronizer::PushPropertiesInternal<>()
 cc::TreeSynchronizer::PushPropertiesInternal<>()
 cc::TreeSynchronizer::PushProperties()
 cc::LayerTreeHost::FinishCommitOnImplThread()
 cc::SingleThreadProxy::DoCommit()
 cc::SingleThreadProxy::CommitAndComposite()
 cc::SingleThreadProxy::CompositeImmediately()
 ui::Compositor::Draw()
 base::MessageLoop::RunTask()
 base::MessageLoop::DeferOrRunPendingTask()
 base::MessageLoop::DoWork()
 base::MessagePumpGlib::RunWithDispatcher()
 base::MessageLoop::RunHandler()
 base::RunLoop::Run()
 content::BrowserMainLoop::MainMessageLoopRun()
 content::BrowserMainLoop::RunMainMessageLoopParts()
 content::BrowserMainRunnerImpl::Run()
 ShellBrowserMain()
 content::ShellMainDelegate::RunProcess()
 content::RunNamedProcessTypeMain()
 content::ContentMainRunnerImpl::Run()
 content::ContentMain()
 main
 __libc_start_main
```

## child to parent
* parent
```
 gpu::gles2::GLES2Implementation::InsertSyncPointCHROMIUM()
 cc::ResourceProvider::DeleteAndReturnUnusedResourcesToChild()
 cc::ResourceProvider::DeclareUsedResourcesFromChild()
 cc::DelegatedRendererLayerImpl::SetFrameData()
 cc::DelegatedRendererLayer::PushPropertiesTo()
 cc::TreeSynchronizer::PushPropertiesInternal<>()
 cc::TreeSynchronizer::PushPropertiesInternal<>()
 cc::TreeSynchronizer::PushPropertiesInternal<>()
 cc::TreeSynchronizer::PushPropertiesInternal<>()
 cc::TreeSynchronizer::PushPropertiesInternal<>()
 cc::TreeSynchronizer::PushPropertiesInternal<>()
 cc::TreeSynchronizer::PushProperties()
 cc::LayerTreeHost::FinishCommitOnImplThread()
 cc::SingleThreadProxy::DoCommit()
 cc::SingleThreadProxy::CommitAndComposite()
 cc::SingleThreadProxy::CompositeImmediately()
 ui::Compositor::Draw()
 base::MessageLoop::RunTask()
 ...
 __libc_start_main
```
* child
```
 cc::ResourceProvider::ReceiveReturnsFromParent()
 content::CompositorOutputSurface::OnSwapAck()
 _ZN30ViewMsg_SwapCompositorFrameAck8DispatchIN7content23CompositorOutputSurfaceES2_MS2_FvjRKN2cc18CompositorFrameAck
 content::CompositorOutputSurface::OnMessageReceived()
 base::internal::Invoker<>::Run()
 base::MessageLoop::RunTask()
 ...
 clone
```