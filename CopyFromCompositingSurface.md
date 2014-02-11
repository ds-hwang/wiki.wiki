* register
```
 content::RenderWidgetHostViewAura::CopyFromCompositingSurface()
 content::RenderWidgetHostImpl::CopyFromBackingStore()
 content::NavigationEntryScreenshotManager::TakeScreenshotImpl()
 content::NavigationControllerImpl::TakeScreenshot()
 content::WebContentsImpl::DidNavigate()
 content::RenderViewHostImpl::OnNavigate()
 _ZN7content18RenderViewHostImpl17OnMessageReceivedERKN3IPC7MessageE.part.340
 _ZN7content21RenderProcessHostImpl17OnMessageReceivedERKN3IPC7MessageE.part.199
 IPC::ChannelProxy::Context::OnDispatchMessage()
 base::MessageLoop::RunTask()
 base::MessageLoop::DeferOrRunPendingTask()
 base::MessageLoop::DoWork()
 base::MessagePumpGlib::HandleDispatch()
 ...
```

* produce
```
gpu::gles2::GLES2Implementation::ProduceTextureCHROMIUM()
cc::GLRenderer::GetFramebufferPixelsAsync()
cc::GLRenderer::CopyCurrentRenderPassToBitmap()
cc::DirectRenderer::DrawFrame()
cc::LayerTreeHostImpl::DrawLayers()
cc::SingleThreadProxy::DoComposite()
cc::SingleThreadProxy::CommitAndComposite()
cc::SingleThreadProxy::CompositeImmediately()
ui::Compositor::Draw()
base::MessageLoop::RunTask()
base::MessageLoop::DeferOrRunPendingTask()
base::MessageLoop::DoWork()
base::MessagePumpGlib::RunWithDispatcher()
base::MessageLoop::RunHandler()
...
```

* consume
```
 content::GLHelper::CropScaleReadbackAndCleanMailbox()
 content::RenderWidgetHostViewAura::PrepareTextureCopyOutputResult()
 content::RenderWidgetHostViewAura::CopyFromCompositingSurfaceHasResult()
 base::internal::Invoker<>::Run()
 cc::CopyOutputRequest::SendResult()
 cc::RunCopyCallbackOnMainThread()
 base::internal::Invoker<>::Run()
 base::MessageLoop::RunTask()
 base::MessageLoop::DeferOrRunPendingTask()
 base::MessageLoop::DoWork()
 base::MessagePumpGlib::HandleDispatch()
 base::(anonymous namespace)::WorkSourceDispatch()
 g_main_context_dispatch
 ...
```

