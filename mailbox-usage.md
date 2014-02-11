# Overall
* old GL path
```
// make the 1st surface of RenderCompositor
gles2_cmd_decoder.cc(3529)] [.RenderCompositor-0x5f4f046d840]cmd: kProduceTextureCHROMIUMImmediate
mailbox_manager.cc(42)] ProduceTexture id:7 name:���
gles2_cmd_decoder.cc(3529)] [.Compositor-Offscreen-0xbd65c0b22c0]cmd: kConsumeTextureCHROMIUMImmediate
mailbox_manager.cc(34)] ConsumeTexture id:7 name:���
// make the 2nd surface of RenderCompositor
gles2_cmd_decoder.cc(3529)] [.RenderCompositor-0x5f4f046d840]cmd: kProduceTextureCHROMIUMImmediate
mailbox_manager.cc(42)] ProduceTexture id:145 name:ȗ.
gles2_cmd_decoder.cc(3529)] [.Compositor-Offscreen-0xbd65c0b22c0]cmd: kConsumeTextureCHROMIUMImmediate
mailbox_manager.cc(34)] ConsumeTexture id:145 name:ȗ.
// just next frame
gles2_cmd_decoder.cc(3529)] [.Compositor-Offscreen-0xbd65c0b22c0]cmd: kConsumeTextureCHROMIUMImmediate
mailbox_manager.cc(34)] ConsumeTexture id:7 name:���
// make snapshot texture
gles2_cmd_decoder.cc(3529)] [.Compositor-0xbd65c0b2c60]cmd: kProduceTextureCHROMIUMImmediate
mailbox_manager.cc(42)] ProduceTexture id:148 name:�PM
// consume snapshot texture
gles2_cmd_decoder.cc(3529)] [.Compositor-Offscreen-0xbd65c0b22c0]cmd: kConsumeTextureCHROMIUMImmediate
mailbox_manager.cc(34)] ConsumeTexture id:148 name:�PM
// make webgl texture
gles2_cmd_decoder.cc(3529)] [.WebGLRenderingContext]cmd: kProduceTextureCHROMIUMImmediate
mailbox_manager.cc(42)] ProduceTexture id:153 name:��k?
// consume webgl texture
gles2_cmd_decoder.cc(3529)] [.RenderCompositor-0xbd65ab23840]cmd: kConsumeTextureCHROMIUMImmediate
mailbox_manager.cc(34)] ConsumeTexture id:153 name:��k?
// just next frame
gles2_cmd_decoder.cc(3529)] [.Compositor-Offscreen-0xbd65c0b22c0]cmd: kConsumeTextureCHROMIUMImmediate
mailbox_manager.cc(34)] ConsumeTexture id:145 name:ȗ.
```

# CopyFromCompositingSurface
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

