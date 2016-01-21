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

# Display creation
* [class diagram](http://www.chromium.org/developers/design-documents/chromium-graphics/surfaces)
```
#2 0x7f90e552f4e6 cc::Display::Initialize()
// call cc::DisplayScheduler::DisplayScheduler() then
#3 0x7f90e55322c0 cc::OnscreenDisplayClient::Initialize()
#4 0x7f90e553aad2 cc::SurfaceDisplayOutputSurface::BindToClient()
#5 0x7f90eac507d2 cc::LayerTreeHostImpl::InitializeRenderer()
#6 0x7f90eac7a5aa cc::SingleThreadProxy::SetOutputSurface()
#7 0x7f90eac379bd cc::LayerTreeHost::SetOutputSurface()
#8 0x7f90ea735ce6 ui::Compositor::SetOutputSurface()
// create  GpuBrowserCompositorOutputSurface, SurfaceDisplayOutputSurface and OnscreenDisplayClient (and Display)
#9 0x7f90ee2961cf content::GpuProcessTransportFactory::EstablishedGpuChannel()
#10 0x7f90ee2977de base::Closure::Run()
#11 0x7f90edd5e469 content::BrowserGpuChannelHostFactory::GpuChannelEstablished()
#12 0x7f90edd5e17c content::BrowserGpuChannelHostFactory::EstablishRequest::FinishOnMain()
#13 0x7f90ea9575cf base::debug::TaskAnnotator::RunTask()
```

# SwapBuffer
* order: 
 * renderer: impl thread: SwapBuffer
 * browser: ack to renderer
 * renderer: SwapBuffers Complete
 * browser: SwapBuffer
 * gpu: SwapBuffers
 * browser: SwapBuffers Complete
* [Begin Frame](https://docs.google.com/presentation/d/1S9QntwRBa89ktD0npMjclTL77h_RysOBoyNsk5O6ctk)

## In detail
* renderer: impl thread: SwapBuffer
```
#1 0x7ff8935cf32c cc::SchedulerStateMachine::DidSwapBuffers()
#2 0x7ff8935c9f79 cc::Scheduler::DidSwapBuffers()
#3 0x7ff89362a17f cc::ProxyImpl::DidSwapBuffersOnImplThread()
#4 0x7ff8922c471a content::CompositorOutputSurface::SwapBuffers() // send ViewHostMsg_SwapCompositorFrame
#5 0x7ff8935540d9 cc::DelegatingRenderer::SwapBuffers()
#6 0x7ff893606923 cc::LayerTreeHostImpl::SwapBuffers()
#7 0x7ff89362c6eb cc::ProxyImpl::DrawAndSwapInternal()
#8 0x7ff89362c3ac cc::ProxyImpl::ScheduledActionDrawAndSwapIfPossible()
#9 0x7ff8935c9c4e cc::Scheduler::ProcessScheduledActions()
#10 0x7ff8935c9238 cc::Scheduler::OnBeginImplFrameDeadline()
#11 0x7ff893ebf4ff base::debug::TaskAnnotator::RunTask()
...
#20 0x7ff88fe0d6aa start_thread
```

* browser: // receive ViewHostMsg_SwapCompositorFrame
```
#4 0x7fe3f02a64e5 content::DelegatedFrameHost::SwapDelegatedFrame() // usually async SendDelegatedFrameAck
#5 0x7fe3efefd49d content::RenderWidgetHostViewAura::OnSwapCompositorFrame()
#6 0x7fe3efef3c34 content::RenderWidgetHostImpl::OnSwapCompositorFrame()
#7 0x7fe3efef2cc7 content::RenderWidgetHostImpl::OnMessageReceived() // receive ViewHostMsg_SwapCompositorFrame
#8 0x7fe3efee2219 content::RenderProcessHostImpl::OnMessageReceived()
#9 0x7fe3ebb58e4e IPC::ChannelProxy::Context::OnDispatchMessage()
#10 0x7fe3ec9944ff base::debug::TaskAnnotator::RunTask()
```

* browser: ack to renderer
```
#1 0x7f722b347ac8 content::RenderWidgetHostViewAura::DelegatedFrameHostSendCompositorSwapAck()
#2 0x7f722b6ebae3 content::DelegatedFrameHost::SendDelegatedFrameAck()
#3 0x7f72229c3481 cc::Surface::RunDrawCallbacks()
#4 0x7f72229bd452 cc::Display::DrawAndSwap() // go to browser: SwapBuffer
#5 0x7f72229c0214 cc::DisplayScheduler::DrawAndSwap()
#6 0x7f72229bf4a3 cc::DisplayScheduler::OnBeginFrameDeadline()
#7 0x7f7227dd94ff base::debug::TaskAnnotator::RunTask()
```

* renderer: SwapBuffers Complete
```
#1 0x7f51a23c343b cc::SchedulerStateMachine::DidSwapBuffersComplete()
#2 0x7f51a23be121 cc::Scheduler::DidSwapBuffersComplete()
#3 0x7f51a241e279 cc::ProxyImpl::DidSwapBuffersCompleteOnImplThread()
#4 0x7f51a10b8a23 content::CompositorOutputSurface::OnMessageReceived() // ViewMsg_SwapCompositorFrameAck
#5 0x7f51a10b7ccb content::CompositorForwardingMessageFilter::ProcessMessageOnCompositorThread()
#6 0x7f51a2cb34ff base::debug::TaskAnnotator::RunTask()
```

* browser: SwapBuffer
```
#0 0x7f8391fc64be cc::DisplayScheduler::DidSwapBuffers()
#1 0x7f838979312c cc::Display::DidSwapBuffers()
#2 0x7f8390499f5c content::GpuBrowserCompositorOutputSurface::SwapBuffers() // kick gpu
#2 0x7f8390499f5c content::GpuSurfacelessBrowserCompositorOutputSurface::SwapBuffers() // if ozone freon
#3 0x7f8391676e53 cc::GLRenderer::SwapBuffers()
#4 0x7f8389792d8e cc::Display::DrawAndSwap()
#5 0x7f83897953d4 cc::DisplayScheduler::DrawAndSwap()
#6 0x7f8389794663 cc::DisplayScheduler::OnBeginFrameDeadline()
#7 0x7f8391fc74ff base::debug::TaskAnnotator::RunTask()
...
#10 0x7f8391fb4780 base::(anonymous namespace)::WorkSourceDispatch()
```

* gpu: SwapBuffers
 * **NOTE**: desktop linux goes to sync SwapBuffer `FinishSwapBuffers(surface_->SwapBuffers());`
 * However, ChromeOS use **Async Swap**: see next chapter.
```
#1 0x7f1311901cbb content::GpuCommandBufferStub::SendSwapBuffersCompleted() // send GpuCommandBufferMsg_SwapBuffersCompleted
#2 0x7f1311903eb9 content::PassThroughImageTransportSurface::SwapBuffers() // real SwapBuffer
#3 0x7f130d0160e5 gpu::gles2::GLES2DecoderImpl::DoSwapBuffers()
#4 0x7f130cff30d6 gpu::gles2::GLES2DecoderImpl::HandleSwapBuffers()
#5 0x7f130d004423 gpu::gles2::GLES2DecoderImpl::DoCommandsImpl<>()
#6 0x7f130cfc6406 gpu::CommandParser::ProcessCommands()
#7 0x7f130d01f895 gpu::GpuScheduler::PutChanged()
#8 0x7f13118fe87d content::GpuCommandBufferStub::OnAsyncFlush()
#9 0x7f13118fc291 content::GpuCommandBufferStub::OnMessageReceived()
#10 0x7f131191b447 content::MessageRouter::RouteMessage()
#11 0x7f13118f2cf5 content::GpuChannel::HandleMessage()
#12 0x7f130e1234ff base::debug::TaskAnnotator::RunTask()
...
#15 0x7f130e11075a base::(anonymous namespace)::WorkSourceDispatch()
```

* browser: SwapBuffers Complete
```
#1 0x7fd61ff329f7 cc::DisplayScheduler::DidSwapBuffersComplete()
#2 0x7fd61ff2f135 cc::Display::DidSwapBuffersComplete()
#3 0x7fd626c36094 base::CancelableCallback<>::Forward()
#4 0x7fd626ad5497 content::CommandBufferProxyImpl::OnSwapBuffersCompleted()
#5 0x7fd626ad50f7 content::CommandBufferProxyImpl::OnMessageReceived() // GpuCommandBufferMsg_SwapBuffersCompleted
#6 0x7fd6287634ff base::debug::TaskAnnotator::RunTask()
...
#9 0x7fd62875075a base::(anonymous namespace)::WorkSourceDispatch()
```

## Async Swap
* See following code in `gpu::gles2::GLES2DecoderImpl::DoSwapBuffers()`
```
surface_->SwapBuffersAsync(base::Bind(&GLES2DecoderImpl::FinishSwapBuffers,
                                          base::AsWeakPtr(this)));
```

* it registers async swap to drm_treahd
```
#1 0x0000b270daba gfx::(anonymous namespace)::GLSurfaceOzoneSurfaceless::SwapBuffersAsync()
#2 0x0000b576f08a content::PassThroughImageTransportSurface::SwapBuffersAsync()
#3 0x0000b57c9c30 gpu::gles2::GLES2DecoderImpl::DoSwapBuffers()
#4 0x0000b57ca2ca gpu::gles2::GLES2DecoderImpl::HandleSwapBuffers()
#5 0x0000b57c902a gpu::gles2::GLES2DecoderImpl::DoCommandsImpl<>()
#6 0x0000b580c3f6 gpu::CommandParser::ProcessCommands()
#7 0x0000b57d9936 gpu::GpuScheduler::PutChanged()
#8 0x0000b57691b2 content::GpuCommandBufferStub::OnAsyncFlush()
#9 0x0000b576c6fe content::GpuCommandBufferStub::OnMessageReceived()
#10 0x0000b5768932 content::GpuChannel::HandleMessage()
#11 0x0000b1d6313a base::debug::TaskAnnotator::RunTask()
```

* **NOTE** ARM goes to |has_implicit_external_sync_| path.
 * but strangely it use EGLSyncKHR while GLFenceARB is default
```
#1 0x0000b2596d5e ui::DrmWindowProxy::SchedulePageFlip()
#2 0x0000b2597708 ui::GbmSurfaceless::OnSwapBuffersAsync()
#3 0x0000b26ce958 gfx::(anonymous namespace)::GLSurfaceOzoneSurfaceless::SubmitFrame()
#4 0x0000b1d09a6c base::(anonymous namespace)::PostTaskAndReplyRelay::RunReplyAndSelfDestruct()
#5 0x0000b1d2413a base::debug::TaskAnnotator::RunTask()
```

* ack stack
```
#1 0x0000b5726486 content::GpuCommandBufferStub::SendSwapBuffersCompleted()
#2 0x0000b57299ea content::PassThroughImageTransportSurface::FinishSwapBuffersAsync()
#3 0x0000b5729562 SwapCompletionCallback() made by PassThroughImageTransportSurface::SwapBuffersAsync
#4 0x0000b26c89e6 gfx::(anonymous namespace)::GLSurfaceOzoneSurfaceless::SwapCompleted()
#5 0x0000b196895e SwapCompletionCallback() made by GLSurfaceOzoneSurfaceless::SwapBuffersAsync()
#6 0x0000b1d1e13a base::debug::TaskAnnotator::RunTask()
```

### max_pending_swaps
* Desktop Linux : 1
* ChromeOS : 2 