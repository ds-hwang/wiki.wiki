# update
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
 [0x7f043bffd108] base::MessageLoop::DeferOrRunPendingTask()
 [0x7f043bfff250] base::MessageLoop::DoWork()
 [0x7f043c0018e9] base::MessagePumpDefault::Run()
 [0x7f043bfffbea] base::MessageLoop::RunInternal()
 [0x7f043c024628] base::RunLoop::Run()
 [0x7f043bffb5a4] base::MessageLoop::Run()
 [0x7f0437ddcae8] content::RendererMain()
 [0x7f0437821831] content::RunZygote()
 [0x7f0437821d1b] content::RunNamedProcessTypeMain()
 [0x7f0437821dbc] content::ContentMainRunnerImpl::Run()
 [0x7f0437820a61] content::ContentMain()
 [0x0000004360d0] main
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
 [0x7fd7ec13a108] base::MessageLoop::DeferOrRunPendingTask()
 [0x7fd7ec13c250] base::MessageLoop::DoWork()
 [0x7fd7ec13e8e9] base::MessagePumpDefault::Run()
 [0x7fd7ec13cbea] base::MessageLoop::RunInternal()
 [0x7fd7ec161628] base::RunLoop::Run()
 [0x7fd7ec1385a4] base::MessageLoop::Run()
 [0x7fd7e7f19ae8] ^Ccontent::RendererMain()
 [0x7fd7e795e831] content::RunZygote()
 [0x7fd7e795ed1b] content::RunNamedProcessTypeMain()
 [0x7fd7e795edbc] content::ContentMainRunnerImpl::Run()
 [0x7fd7e795da61] content::ContentMain()
 [0x0000004360d0] main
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
 [0x7f326820e108] base::MessageLoop::DeferOrRunPendingTask()
 [0x7f3268210250] base::MessageLoop::DoWork()
 [0x7f32682128e9] base::MessagePumpDefault::Run()
 [0x7f3268210bea] base::MessageLoop::RunInternal()
 [0x7f3268235628] base::RunLoop::Run()
 [0x7f326820c5a4] base::MessageLoop::Run()
 [0x7f3268252c21] base::Thread::ThreadMain()
 [0x7f326824c663] base::(anonymous namespace)::ThreadFunc()
 [0x7f3262c09f6e] start_thread
 [0x7f32629349cd] clone
```