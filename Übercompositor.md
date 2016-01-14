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

# SwapBuffer
* browser
```
#0 0x7faaff7004be base::debug::StackTrace::StackTrace()
#1 0x7faafee1132c cc::SchedulerStateMachine::DidSwapBuffers()
#2 0x7faafee0bf79 cc::Scheduler::DidSwapBuffers()
#3 0x7faafee76869 cc::SingleThreadProxy::DidSwapBuffersOnImplThread()
#4 0x7faaf6ed98cf cc::SurfaceDisplayOutputSurface::SwapBuffers()
#5 0x7faafed960d9 cc::DelegatingRenderer::SwapBuffers()
#6 0x7faafee48923 cc::LayerTreeHostImpl::SwapBuffers()
#7 0x7faafee774b6 cc::SingleThreadProxy::DoComposite()
#8 0x7faafee78202 cc::SingleThreadProxy::ScheduledActionDrawAndSwapIfPossible()
#9 0x7faafee0bc4e cc::Scheduler::ProcessScheduledActions()
#10 0x7faafee0b238 cc::Scheduler::OnBeginImplFrameDeadline()
#11 0x7faaff7014ff base::debug::TaskAnnotator::RunTask()
#12 0x7faaff7285fb base::MessageLoop::RunTask()
#13 0x7faaff728cab base::MessageLoop::DoWork()
#14 0x7faaff6ee449 base::MessagePumpGlib::Run()
#15 0x7faaff72811c base::MessageLoop::RunHandler()
#16 0x7faaff74625c base::RunLoop::Run()
#17 0x7faafd58f5ec content::BrowserMainLoop::MainMessageLoopRun()
#18 0x7faafd58f394 content::BrowserMainLoop::RunMainMessageLoopParts()
#19 0x7faafd5929a8 content::BrowserMainRunnerImpl::Run()
#20 0x000000451fc3 ShellBrowserMain()
#21 0x000000447b32 content::ShellMainDelegate::RunProcess()
#22 0x7faafd4f0ca1 content::RunNamedProcessTypeMain()
#23 0x7faafd4f17bb content::ContentMainRunnerImpl::Run()
#24 0x7faafd4f0320 content::ContentMain()
#25 0x000000446a6a main
#26 0x7faafb29ea40 __libc_start_main
#27 0x000000446961 <unknown>
```

* renderer: impl thread
```
#0 0x7ff893ebe4be base::debug::StackTrace::StackTrace()
#1 0x7ff8935cf32c cc::SchedulerStateMachine::DidSwapBuffers()
#2 0x7ff8935c9f79 cc::Scheduler::DidSwapBuffers()
#3 0x7ff89362a17f cc::ProxyImpl::DidSwapBuffersOnImplThread()
#4 0x7ff8922c471a content::CompositorOutputSurface::SwapBuffers()
#5 0x7ff8935540d9 cc::DelegatingRenderer::SwapBuffers()
#6 0x7ff893606923 cc::LayerTreeHostImpl::SwapBuffers()
#7 0x7ff89362c6eb cc::ProxyImpl::DrawAndSwapInternal()
#8 0x7ff89362c3ac cc::ProxyImpl::ScheduledActionDrawAndSwapIfPossible()
#9 0x7ff8935c9c4e cc::Scheduler::ProcessScheduledActions()
#10 0x7ff8935c9238 cc::Scheduler::OnBeginImplFrameDeadline()
#11 0x7ff893ebf4ff base::debug::TaskAnnotator::RunTask()
#12 0x7ff893ee65fb base::MessageLoop::RunTask()
#13 0x7ff893ee6cab base::MessageLoop::DoWork()
#14 0x7ff893ee843f base::MessagePumpDefault::Run()
#15 0x7ff893ee611c base::MessageLoop::RunHandler()
#16 0x7ff893f0425c base::RunLoop::Run()
#17 0x7ff893ee5290 base::MessageLoop::Run()
#18 0x7ff893f2ff72 base::Thread::ThreadMain()
#19 0x7ff893f29947 base::(anonymous namespace)::ThreadFunc()
#20 0x7ff88fe0d6aa start_thread
#21 0x7ff88fb42eed clone
```