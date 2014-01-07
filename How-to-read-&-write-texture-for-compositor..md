# webgl and a2dc texture copy
## copy texture
* both direct rendering & delegated rendering
```
 [0x7fd7eb66a259] WebCore::Canvas2DLayerBridge::prepareMailbox()
 [0x7fe0927541e4] _ZN7WebCore19Canvas2DLayerBridge14prepareMailboxEPN5blink25WebExternalTextureMailboxEPNS1_17WebExternalBitmapE.part.39
 [0x7fe08b11bb51] webkit::WebExternalTextureLayerImpl::PrepareTextureMailbox()
 [0x7fe09301a219] cc::TextureLayer::Update()
 [0x7fe0930b5abc] cc::LayerTreeHost::PaintLayerContents()
 [0x7fe0930b5f27] cc::LayerTreeHost::UpdateLayers()
 [0x7fe0930b6c38] cc::LayerTreeHost::UpdateLayers()
 [0x7fe0930e7c1e] cc::ThreadProxy::BeginMainFrame()
 [0x7fe0930eb698] base::internal::RunnableAdapter<>::Run()
 [0x7fe0930eb745] base::internal::InvokeHelper<>::MakeItSo()
 [0x7fe0930eb7e5] base::internal::Invoker<>::Run()
 [0x7fe093222378] base::MessageLoop::RunTask()
 [0x7fe093223108] base::MessageLoop::DeferOrRunPendingTask()
 [0x7fe093225250] base::MessageLoop::DoWork()
 [0x7fe0932278e9] base::MessagePumpDefault::Run()
 [0x7fe093225bea] base::MessageLoop::RunInternal()
 [0x7fe09324a628] base::RunLoop::Run()
 [0x7fe0932215a4] base::MessageLoop::Run()
 [0x7fe08f002ae8] content::RendererMain()
 [0x7fe08ea47831] content::RunZygote()
 [0x7fe08ea47d1b] content::RunNamedProcessTypeMain()
 [0x7fe08ea47dbc] content::ContentMainRunnerImpl::Run()
 [0x7fe08ea46a61] content::ContentMain()
 [0x0000004360d0] main
 [0x7fd7e6787de5] __libc_start_main
```

## release texture
* direct rendering
 * main thread
```
[0x7f043b52789a] WebCore::DrawingBuffer::mailboxReleased()
 [0x7f0433ef5985] _ZN6webkit27WebExternalTextureLayerImpl17DidReleaseMailboxEN4base7WeakPtrIS0_EERKN5blink25WebExternalTextureMailboxEPNS_21WebExternalBitmapImplEjb.part.38
 [0x7f0433ef53d4] base::internal::Invoker<>::Run()
 [0x7f043be67385] cc::SingleReleaseCallback::Run()
 [0x7f043bdf2db6] cc::TextureLayer::MailboxHolder::InternalRelease()
 [0x7f043be8391a] cc::BlockingTaskRunner::SetCapture()
 [0x7f043be839ce] cc::BlockingTaskRunner::CapturePostTasks::~CapturePostTasks()
 [0x7f043bec1f91] cc::ThreadProxy::BeginMainFrame()
 [0x7f043bec5698] base::internal::RunnableAdapter<>::Run()
 [0x7f043bec5745] base::internal::InvokeHelper<>::MakeItSo()
 [0x7f043bec57e5] base::internal::Invoker<>::Run()
 [0x7f043bffc378] base::MessageLoop::RunTask()
...
 [0x7f043664ade5] __libc_start_main
```
 * impl thread
```
 [0x7ff349e6874a] cc::TextureLayer::MailboxHolder::ReturnAndReleaseOnImplThread()
 [0x7ff349edc585] cc::SingleReleaseCallback::Run()
 [0x7ff349ecf560] cc::ResourceProvider::DeleteResourceInternal()
 [0x7ff349ecfcd4] cc::ResourceProvider::DeleteResource()
 [0x7ff349e69dc1] cc::TextureLayerImpl::FreeTextureMailbox()
 [0x7ff349e6a74b] cc::TextureLayerImpl::SetTextureMailbox()
 [0x7ff349e694f4] cc::TextureLayer::PushPropertiesTo()
 [0x7ff349f3b237] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7ff349f3b17a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7ff349f3b17a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7ff349f3b17a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7ff349f3b17a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7ff349f3b17a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7ff349f3b17a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7ff349f3b17a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7ff349f3b2c7] cc::TreeSynchronizer::PushProperties()
 [0x7ff349f03d7f] cc::LayerTreeHost::FinishCommitOnImplThread()
 [0x7ff349f327bd] cc::ThreadProxy::ScheduledActionCommit()
 [0x7ff349ef0b7a] cc::Scheduler::ProcessScheduledActions()
 [0x7ff349ef1b66] cc::Scheduler::FinishCommit()
 [0x7ff349f2fe50] cc::ThreadProxy::ReadyToFinalizeTextureUpdates()
 [0x7ff34a071378] base::MessageLoop::RunTask()
 [0x7ff34a072108] base::MessageLoop::DeferOrRunPendingTask()
 [0x7ff34a074250] base::MessageLoop::DoWork()
 [0x7ff34a0768e9] base::MessagePumpDefault::Run()
 [0x7ff34a074bea] base::MessageLoop::RunInternal()
 [0x7ff34a099628] base::RunLoop::Run()
 [0x7ff34a0705a4] base::MessageLoop::Run()
 [0x7ff34a0b6c21] base::Thread::ThreadMain()
 [0x7ff34a0b0663] base::(anonymous namespace)::ThreadFunc()
 [0x7ff344a6df6e] start_thread
 [0x7ff3447989cd] clone
```

* delegated rendering
 * in main thread
```
 [0x7fd7eb66a259] WebCore::Canvas2DLayerBridge::mailboxReleased()
 [0x7fd7e4032985] _ZN6webkit27WebExternalTextureLayerImpl17DidReleaseMailboxEN4base7WeakPtrIS0_EERKN5blink25WebExternalTextureMailboxEPNS_21WebExternalBitmapImplEjb.part.38
 [0x7fd7e40323d4] base::internal::Invoker<>::Run()
 [0x7fd7ebfa4385] cc::SingleReleaseCallback::Run()
 [0x7fd7ebf2fdb6] cc::TextureLayer::MailboxHolder::InternalRelease()
 [0x7fd7ec139378] base::MessageLoop::RunTask()
...
 [0x7fd7e6787de5] __libc_start_main
```
 * impl thread
```
 [0x7f326800474a] cc::TextureLayer::MailboxHolder::ReturnAndReleaseOnImplThread()
 [0x7f3268078585] cc::SingleReleaseCallback::Run()
 [0x7f326806b560] cc::ResourceProvider::DeleteResourceInternal()
 [0x7f326807384f] cc::ResourceProvider::ReceiveReturnsFromParent()
 [0x7f3263ef9138] content::CompositorOutputSurface::OnSwapAck()
 [0x7f3263ef91c0] _ZN30ViewMsg_SwapCompositorFrameAck8DispatchIN7content23CompositorOutputSurfaceES2_MS2_FvjRKN2cc18CompositorFrameAckEEEEbPKN3IPC7MessageEPT_PT0_T1_.isra.13
 [0x7f3263ef9d57] content::CompositorOutputSurface::OnMessageReceived()
 [0x7f3266b99abf] base::internal::Invoker<>::Run()
 [0x7f326820d378] base::MessageLoop::RunTask()
...
 [0x7f32629349cd] clone
```

## sync point
### direct rendering
```
r: a2dc i INSERT sync_point:330 pid:8234
prepare 330
r: comp i INSERT sync_point:331 pid:8234
release 331
r: a2dc w WAIT sync_point:330 pid:8234
b: aura i INSERT sync_point:332 pid:8212
r: comp w WAIT sync_point:331 pid:8234
```

* webgl (or a2dc) notify texture ready to compositor.
 * insert
```
 [0x7f6acebac133] gpu::gles2::GLES2Implementation::InsertSyncPointCHROMIUM()
 [0x7f6ad8456464] WebCore::DrawingBuffer::prepareMailbox()
 [0x7f6ad0e24b51] webkit::WebExternalTextureLayerImpl::PrepareTextureMailbox()
 [0x7f6ad8d23219] cc::TextureLayer::Update()
 [0x7f6ad8dbeabc] cc::LayerTreeHost::PaintLayerContents()
 [0x7f6ad8dbef27] cc::LayerTreeHost::UpdateLayers()
 [0x7f6ad8dbfc38] cc::LayerTreeHost::UpdateLayers()
 [0x7f6ad8df0d9f] cc::ThreadProxy::BeginMainFrame()
 [0x7f6ad8df4698] base::internal::RunnableAdapter<>::Run()
 [0x7f6ad8df4745] base::internal::InvokeHelper<>::MakeItSo()
 [0x7f6ad8df47e5] base::internal::Invoker<>::Run()
 [0x7f6ad8f2b378] base::MessageLoop::RunTask()
...
 [0x7f6ad3579de5] __libc_start_main
```
 * wait
```
// WebGL
 [0x7f259dce18bc] gpu::gles2::GLES2Implementation::WaitSyncPointCHROMIUM()
 [0x7f25a7ebdefd] cc::ResourceProvider::LockForRead()
 [0x7f25a7ebdf7a] cc::ResourceProvider::ScopedReadLockGL::ScopedReadLockGL()
 [0x7f25a7e742a1] _ZN2cc10GLRenderer21FlushTextureQuadCacheEv.part.302
 [0x7f25a7e80b42] cc::GLRenderer::DoDrawQuad()
 [0x7f25a7e63c48] cc::DirectRenderer::DrawRenderPass()
 [0x7f25a7e641a6] cc::DirectRenderer::DrawFrame()
 [0x7f25a7f0bb38] cc::LayerTreeHostImpl::DrawLayers()
 [0x7f25a7f26dde] cc::ThreadProxy::DrawSwapReadbackInternal()
 [0x7f25a7f279bf] cc::ThreadProxy::ScheduledActionDrawAndSwapIfPossible()
 [0x7f25a7edec72] cc::Scheduler::DrawAndSwapIfPossible()
 [0x7f25a7edf948] cc::Scheduler::ProcessScheduledActions()
 [0x7f25a7edfc69] cc::Scheduler::OnBeginImplFrameDeadline()
 [0x7f25a8060378] base::MessageLoop::RunTask()
...
 [0x7f25a27879cd] clone

// A2DC
 [0x7f4bd8a3d8bc] gpu::gles2::GLES2Implementation::WaitSyncPointCHROMIUM()
 [0x7f4be2c19efd] cc::ResourceProvider::LockForRead()
 [0x7f4be2c19f7a] cc::ResourceProvider::ScopedReadLockGL::ScopedReadLockGL()
 [0x7f4be2bd02a1] _ZN2cc10GLRenderer21FlushTextureQuadCacheEv.part.302
 [0x7f4be2bbfc5d] cc::DirectRenderer::DrawRenderPass()
 [0x7f4be2bc01a6] cc::DirectRenderer::DrawFrame()
 [0x7f4be2c67b38] cc::LayerTreeHostImpl::DrawLayers()
 [0x7f4be2c82dde] cc::ThreadProxy::DrawSwapReadbackInternal()
 [0x7f4be2c839bf] cc::ThreadProxy::ScheduledActionDrawAndSwapIfPossible()
 [0x7f4be2c3ac72] cc::Scheduler::DrawAndSwapIfPossible()
 [0x7f4be2c3b948] cc::Scheduler::ProcessScheduledActions()
 [0x7f4be2c3bc69] cc::Scheduler::OnBeginImplFrameDeadline()
 [0x7f4be2dbc378] base::MessageLoop::RunTask()
...
 [0x7f4bdd4e39cd] clone
```

* compositor notify rendering done to webgl (or a2dc).
 * insert
```
 [0x7f6acebac133] gpu::gles2::GLES2Implementation::InsertSyncPointCHROMIUM()
 [0x7f6ad8d895e9] cc::ResourceProvider::DeleteResourceInternal()
 [0x7f6ad8d89ad4] cc::ResourceProvider::DeleteResource()
 [0x7f6ad8d23bc1] cc::TextureLayerImpl::FreeTextureMailbox()
 [0x7f6ad8d2454b] cc::TextureLayerImpl::SetTextureMailbox()
 [0x7f6ad8d22a34] cc::TextureLayer::PushPropertiesTo()
 [0x7f6ad8df5037] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f6ad8df4f7a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f6ad8df4f7a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f6ad8df4f7a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f6ad8df4f7a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f6ad8df4f7a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f6ad8df4f7a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f6ad8df4f7a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f6ad8df50c7] cc::TreeSynchronizer::PushProperties()
 [0x7f6ad8dbdb7f] cc::LayerTreeHost::FinishCommitOnImplThread()
 [0x7f6ad8dec5bd] cc::ThreadProxy::ScheduledActionCommit()
 [0x7f6ad8daa97a] cc::Scheduler::ProcessScheduledActions()
 [0x7f6ad8dab966] cc::Scheduler::FinishCommit()
 [0x7f6ad8de9c50] cc::ThreadProxy::ReadyToFinalizeTextureUpdates()
 [0x7f6ad8f2b378] base::MessageLoop::RunTask()
...
 [0x7f6ad36529cd] clone
```
 * wait
```
 [0x7f259dce18bc] gpu::gles2::GLES2Implementation::WaitSyncPointCHROMIUM()
 [0x7f25a758a774] WebCore::DrawingBuffer::recycledMailbox()
 [0x7f25a758b3a6] WebCore::DrawingBuffer::prepareMailbox()
 [0x7f259ff59b51] webkit::WebExternalTextureLayerImpl::PrepareTextureMailbox()
 [0x7f25a7e58219] cc::TextureLayer::Update()
 [0x7f25a7ef3abc] cc::LayerTreeHost::PaintLayerContents()
 [0x7f25a7ef3f27] cc::LayerTreeHost::UpdateLayers()
 [0x7f25a7ef4c38] cc::LayerTreeHost::UpdateLayers()
 [0x7f25a7f25d9f] cc::ThreadProxy::BeginMainFrame()
 [0x7f25a7f29698] base::internal::RunnableAdapter<>::Run()
 [0x7f25a7f29745] base::internal::InvokeHelper<>::MakeItSo()
 [0x7f25a7f297e5] base::internal::Invoker<>::Run()
 [0x7f25a8060378] base::MessageLoop::RunTask()
...
 [0x7f25a26aede5] __libc_start_main
```

* Optional: browser(Aura) notify DidCommit to RenderWidgetHostViewAura::OnSwapCompositorFrame()
 * insert
```
 [0x7fbad5304978] gpu::gles2::GLES2Implementation::InsertSyncPointCHROMIUM()
 [0x7fbadaedadfc] content::GpuProcessTransportFactory::InsertSyncPoint()
 [0x7fbadb14863b] content::(anonymous namespace)::AcknowledgeBufferForGpu()
 [0x7fbadb14844d] base::internal::Invoker<>::Run()
 [0x7fbadb14c5f6] content::RenderWidgetHostViewAura::RunOnCommitCallbacks()
 [0x7fbadb14c655] content::RenderWidgetHostViewAura::OnCompositingDidCommit()
 [0x7fbad5e7dc32] ui::Compositor::DidCommit()
 [0x7fbadf575385] cc::SingleThreadProxy::DoCommit()
 [0x7fbadf5758e8] cc::SingleThreadProxy::CommitAndComposite()
 [0x7fbadf575aed] cc::SingleThreadProxy::CompositeImmediately()
 [0x7fbad5e8012a] ui::Compositor::Draw()
 [0x7fbadf6b8c18] base::MessageLoop::RunTask()
 ...
 [0x7fbad9ce3de5] __libc_start_main
```
 * wait
 * Only MailboxCompositorOutputSurface DO wait.
```
void CompositorOutputSurface::SwapBuffers(cc::CompositorFrame* frame) {
  if (use_swap_compositor_frame_message_) {
    Send(new ViewHostMsg_SwapCompositorFrame(routing_id_,
                                             output_surface_id_,
                                             *frame));
    DidSwapBuffers();
    return;
  }
  ...
}

void RenderWidgetHostViewAura::OnSwapCompositorFrame(
    uint32 output_surface_id,
    scoped_ptr<cc::CompositorFrame> frame) {
  ...
  if (frame->delegated_frame_data) {
    ...
    return;
  }
  ...
  factory->WaitSyncPoint(frame->gl_frame_data->sync_point);
  ...
}
```

### delegated rendering
```
r: a2dc i [7797:7797:0107/180346:705393643985:.cc(3761)] INSERT sync_point:512 pid:7797
prepare 512
r: deleg i [7797:7808:0107/180346:705393644533:.cc(3761)] INSERT sync_point:513 pid:7797
b: a2dc w [7774:7774:0107/180346:705393644931:.h(1743)] WAIT sync_point:512 pid:7774
b: deleg-r i [7774:7774:0107/180346:705393645074:.cc(3761)] INSERT sync_point:514 pid:7774
release 514
r: deleg w [7797:7797:0107/180346:705393660405:.h(1743)] WAIT sync_point:514 pid:7797
```

* a2dc notify texture ready to compositor.
 * renderer::a2dc insert sync point
```
 [0x7f1fc48a8978] gpu::gles2::GLES2Implementation::InsertSyncPointCHROMIUM()
 [0x7f1fce18aa84] WebCore::Canvas2DLayerBridge::prepareMailbox()
 [0x7f1fc6b32b51] webkit::WebExternalTextureLayerImpl::PrepareTextureMailbox()
 [0x7f1fcea56409] cc::TextureLayer::Update()
 [0x7f1fceaf140c] cc::LayerTreeHost::PaintLayerContents()
 [0x7f1fceaf1877] cc::LayerTreeHost::UpdateLayers()
 [0x7f1fceaf2588] cc::LayerTreeHost::UpdateLayers()
 [0x7f1fceb2356e] cc::ThreadProxy::BeginMainFrame()
 [0x7f1fceb26fe8] base::internal::RunnableAdapter<>::Run()
 [0x7f1fceb27095] base::internal::InvokeHelper<>::MakeItSo()
 [0x7f1fceb27135] base::internal::Invoker<>::Run()
 [0x7f1fcec5cc18] base::MessageLoop::RunTask()
 ...
 [0x7f1fc9287de5] __libc_start_main
```

 * renderer::delegated insert sync point : USELESS
```
 [0x7f1fc48a8978] gpu::gles2::GLES2Implementation::InsertSyncPointCHROMIUM()
 [0x7f1fceabce4a] cc::ResourceProvider::PrepareSendToParent()
 [0x7f1fcea606e0] cc::DelegatingRenderer::DrawFrame()
 [0x7f1fceb09488] cc::LayerTreeHostImpl::DrawLayers()
 [0x7f1fceb2472e] cc::ThreadProxy::DrawSwapReadbackInternal()
 [0x7f1fceb2530f] cc::ThreadProxy::ScheduledActionDrawAndSwapIfPossible()
 [0x7f1fceadc5d2] cc::Scheduler::DrawAndSwapIfPossible()
 [0x7f1fceadd2a8] cc::Scheduler::ProcessScheduledActions()
 [0x7f1fceadd5c9] cc::Scheduler::OnBeginImplFrameDeadline()
 [0x7f1fcec5cc18] base::MessageLoop::RunTask()
 ...
 [0x7f1fc93609cd] clone
```

 * browser::a2dc wait sync point
```
 [0x7fa2a8fffa02] gpu::gles2::GLES2Implementation::WaitSyncPointCHROMIUM()
 [0x7fa2b3218f4e] cc::ResourceProvider::ReceiveFromChild()
 [0x7fa2b318cce9] cc::DelegatedRendererLayerImpl::SetFrameData()
 [0x7fa2b31898c7] cc::DelegatedRendererLayer::PushPropertiesTo()
 [0x7fa2b327e987] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7fa2b327e8ca] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7fa2b327e8ca] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7fa2b327e8ca] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7fa2b327e8ca] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7fa2b327e8ca] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7fa2b327ea17] cc::TreeSynchronizer::PushProperties()
 [0x7fa2b32474cf] cc::LayerTreeHost::FinishCommitOnImplThread()
 [0x7fa2b327033b] cc::SingleThreadProxy::DoCommit()
 [0x7fa2b32708e8] cc::SingleThreadProxy::CommitAndComposite()
 [0x7fa2b3270aed] cc::SingleThreadProxy::CompositeImmediately()
 [0x7fa2a9b7b12a] ui::Compositor::Draw()
 [0x7fa2b33b3c18] base::MessageLoop::RunTask()
 ...
 [0x7fa2ad9dede5] __libc_start_main
```

 * browser::delegated-reverse insert sync point
```
 [0x7f90096d8978] gpu::gles2::GLES2Implementation::InsertSyncPointCHROMIUM()
 [0x7f90138efed8] cc::ResourceProvider::DeleteAndReturnUnusedResourcesToChild()
 [0x7f90138f0751] cc::ResourceProvider::DeclareUsedResourcesFromChild()
 [0x7f9013865ed5] cc::DelegatedRendererLayerImpl::SetFrameData()
 [0x7f90138628c7] cc::DelegatedRendererLayer::PushPropertiesTo()
 [0x7f9013957987] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f90139578ca] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f90139578ca] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f90139578ca] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f90139578ca] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f90139578ca] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f9013957a17] cc::TreeSynchronizer::PushProperties()
 [0x7f90139204cf] cc::LayerTreeHost::FinishCommitOnImplThread()
 [0x7f901394933b] cc::SingleThreadProxy::DoCommit()
 [0x7f90139498e8] cc::SingleThreadProxy::CommitAndComposite()
 [0x7f9013949aed] cc::SingleThreadProxy::CompositeImmediately()
 [0x7f900a25412a] ui::Compositor::Draw()
 [0x7f9013a8cc18] base::MessageLoop::RunTask()
 ...
 [0x7f900e0b7de5] __libc_start_main
```

 * renderer::delegated-reverse wait sync point
```
 [0x7f20ab074a02] gpu::gles2::GLES2Implementation::WaitSyncPointCHROMIUM()
 [0x7f20b4956b7d] WebCore::Canvas2DLayerBridge::prepareMailbox()
 [0x7f20ad2feb51] webkit::WebExternalTextureLayerImpl::PrepareTextureMailbox()
 [0x7f20b5222409] cc::TextureLayer::Update()
 [0x7f20b52bd40c] cc::LayerTreeHost::PaintLayerContents()
 [0x7f20b52bd877] cc::LayerTreeHost::UpdateLayers()
 [0x7f20b52be588] cc::LayerTreeHost::UpdateLayers()
 [0x7f20b52ef56e] cc::ThreadProxy::BeginMainFrame()
 [0x7f20b52f2fe8] base::internal::RunnableAdapter<>::Run()
 [0x7f20b52f3095] base::internal::InvokeHelper<>::MakeItSo()
 [0x7f20b52f3135] base::internal::Invoker<>::Run()
 [0x7f20b5428c18] base::MessageLoop::RunTask()
 ...
 [0x7f20afa53de5] __libc_start_main
```



```
r: webgl i [25521:25521:0103/165037:355404572169:.cc(3761)] INSERT sync_point:38 pid:25521
prepare tex:65 sync:38
release tex:76 sync:37
r: deleg i [25521:25529:0103/165037:355404582829:.cc(3761)] INSERT sync_point:39 pid:25521
b: deleg w [25497:25497:0103/165037:355404583980:_impl_autogen.h(1745)] WAIT sync_point:39 pid:25497
b: webgl w [25497:25497:0103/165037:355404584120:_impl_autogen.h(1745)] WAIT sync_point:38 pid:25497
b: deleg-r i [25497:25497:0103/165037:355404584992:.cc(3761)] INSERT sync_point:40 pid:25497
r: deleg-r w [25521:25529:0103/165037:355404585563:_impl_autogen.h(1745)] WAIT sync_point:40 pid:25521
r: webgl dupl-w [25521:25521:0103/165037:355404637217:_impl_autogen.h(1745)] WAIT sync_point:37 pid:25521

r: webgl i [25521:25521:0103/165037:355404637509:.cc(3761)] INSERT sync_point:41 pid:25521
prepare tex:75 sync:41
release tex:1 sync:40
r: deleg i [25521:25529:0103/165037:355404637873:.cc(3761)] INSERT sync_point:42 pid:25521
b: deleg w [25497:25497:0103/165037:355404638178:_impl_autogen.h(1745)] WAIT sync_point:42 pid:25497
b: webgl w [25497:25497:0103/165037:355404638205:_impl_autogen.h(1745)] WAIT sync_point:41 pid:25497
b: deleg-r i [25497:25497:0103/165037:355404638393:.cc(3761)] INSERT sync_point:43 pid:25497
r: deleg-r w [25521:25529:0103/165037:355404638544:_impl_autogen.h(1745)] WAIT sync_point:43 pid:25521
r: webgl dupl-w [25521:25521:0103/165037:355404640736:_impl_autogen.h(1745)] WAIT sync_point:40 pid:25521
```

* webgl (or a2dc) notify texture ready to compositor.
 * renderer::webgl insert sync point
```
 [0x7f6acebac133] gpu::gles2::GLES2Implementation::InsertSyncPointCHROMIUM()
 [0x7f6ad8456464] WebCore::DrawingBuffer::prepareMailbox()
 [0x7f6ad0e24b51] webkit::WebExternalTextureLayerImpl::PrepareTextureMailbox()
 [0x7f6ad8d23219] cc::TextureLayer::Update()
 [0x7f6ad8dbeabc] cc::LayerTreeHost::PaintLayerContents()
 [0x7f6ad8dbef27] cc::LayerTreeHost::UpdateLayers()
 [0x7f6ad8dbfc38] cc::LayerTreeHost::UpdateLayers()
 [0x7f6ad8df0d9f] cc::ThreadProxy::BeginMainFrame()
 [0x7f6ad8df4698] base::internal::RunnableAdapter<>::Run()
 [0x7f6ad8df4745] base::internal::InvokeHelper<>::MakeItSo()
 [0x7f6ad8df47e5] base::internal::Invoker<>::Run()
 [0x7f6ad8f2b378] base::MessageLoop::RunTask()
...
 [0x7f6ad3579de5] __libc_start_main
```

 * renderer::delegated insert sync point

 * browser::delegated wait sync point
 * browser::webgl wait sync point (same to above)
```
 [0x7f80deffd8bc] gpu::gles2::GLES2Implementation::WaitSyncPointCHROMIUM()
 [0x7f80e91e063e] cc::ResourceProvider::ReceiveFromChild()
 [0x7f80e9153af9] cc::DelegatedRendererLayerImpl::SetFrameData()
 [0x7f80e91506d7] cc::DelegatedRendererLayer::PushPropertiesTo()
 [0x7f80e92460f7] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f80e924603a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f80e924603a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f80e924603a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f80e924603a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f80e924603a] cc::TreeSynchronizer::PushPropertiesInternal<>()
 [0x7f80e9246187] cc::TreeSynchronizer::PushProperties()
 [0x7f80e920ec3f] cc::LayerTreeHost::FinishCommitOnImplThread()
 [0x7f80e9237aab] cc::SingleThreadProxy::DoCommit()
 [0x7f80e9238058] cc::SingleThreadProxy::CommitAndComposite()
 [0x7f80e923825d] cc::SingleThreadProxy::CompositeImmediately()
 [0x7f80dfb6715a] ui::Compositor::Draw()
 [0x7f80e937c378] base::MessageLoop::RunTask()
...
 [0x0000004360d0] main
 [0x7f80e39cade5] __libc_start_main
```

 * browser::delegated-reverse insert sync point

 * renderer::delegated-reverse wait sync point
```
 [0x7f24e4d3a916] gpu::gles2::GLES2Implementation::WaitSyncPointCHROMIUM()
 [0x7f24eef1f6fa] cc::ResourceProvider::ReceiveReturnsFromParent()
 [0x7f24eada5138] content::CompositorOutputSurface::OnSwapAck()
 [0x7f24eada51c0] _ZN30ViewMsg_SwapCompositorFrameAck8DispatchIN7content23CompositorOutputSurfaceES2_MS2_FvjRKN2cc18CompositorFrameAckEEEEbPKN3IPC7MessageEPT_PT0_T1_.isra.13
 [0x7f24eada5d57] content::CompositorOutputSurface::OnMessageReceived()
 [0x7f24eda45abf] base::internal::Invoker<>::Run()
 [0x7f24ef0b9378] base::MessageLoop::RunTask()
...
 [0x7f24e97e09cd] clone
```

 * renderer::webgl duplicated-wait sync point
```
 [0x7f259dce18bc] gpu::gles2::GLES2Implementation::WaitSyncPointCHROMIUM()
 [0x7f25a758a774] WebCore::DrawingBuffer::recycledMailbox()
 [0x7f25a758b3a6] WebCore::DrawingBuffer::prepareMailbox()
 [0x7f259ff59b51] webkit::WebExternalTextureLayerImpl::PrepareTextureMailbox()
 [0x7f25a7e58219] cc::TextureLayer::Update()
 [0x7f25a7ef3abc] cc::LayerTreeHost::PaintLayerContents()
 [0x7f25a7ef3f27] cc::LayerTreeHost::UpdateLayers()
 [0x7f25a7ef4c38] cc::LayerTreeHost::UpdateLayers()
 [0x7f25a7f25d9f] cc::ThreadProxy::BeginMainFrame()
 [0x7f25a7f29698] base::internal::RunnableAdapter<>::Run()
 [0x7f25a7f29745] base::internal::InvokeHelper<>::MakeItSo()
 [0x7f25a7f297e5] base::internal::Invoker<>::Run()
 [0x7f25a8060378] base::MessageLoop::RunTask()
...
 [0x7f25a26aede5] __libc_start_main
```
