* Onscreen GLES2Decoder, onscreen surface
** Browser process : root context
```
#1 0x7fc6fed19f52 content::CommandBufferProxyImpl::Initialize()
#2 0x7fc6fed2f765 content::WebGraphicsContext3DCommandBufferImpl::InitializeCommandBuffer()
#3 0x7fc6fed3065a content::WebGraphicsContext3DCommandBufferImpl::CreateContext()
#4 0x7fc6fed30767 content::WebGraphicsContext3DCommandBufferImpl::MaybeInitializeGL()
#5 0x7fc6fed30b33 content::WebGraphicsContext3DCommandBufferImpl::InitializeOnCurrentThread()
#6 0x7fc6fed1c8f1 content::ContextProviderCommandBuffer::BindToCurrentThread()
#7 0x7fc6fee6fad4 content::GpuProcessTransportFactory::EstablishedGpuChannel()
#8 0x7fc6fee6da7b base::internal::Invoker<>::Run()
#9 0x7fc6fe96704c content::BrowserGpuChannelHostFactory::GpuChannelEstablished()
#10 0x7fc6fe967bc3 content::BrowserGpuChannelHostFactory::EstablishRequest::FinishOnMain()
#11 0x7fc70070c2a7 base::debug::TaskAnnotator::RunTask()
#12 0x7fc7007365a7 base::MessageLoop::RunTask()
#13 0x7fc7007368e1 base::MessageLoop::DeferOrRunPendingTask()
#14 0x7fc700736c6a base::MessageLoop::DoWork()
#15 0x7fc7006fd130 base::MessagePumpLibevent::Run()
#16 0x7fc700752078 base::RunLoop::Run()
#17 0x7fc6fe8984cf content::BrowserMainLoop::MainMessageLoopRun()
#18 0x7fc6fe898560 content::BrowserMainLoop::RunMainMessageLoopParts()
#19 0x7fc6fe89b51d content::BrowserMainRunnerImpl::Run()
#20 0x00000044dc32 ShellBrowserMain()
#21 0x0000004455a5 content::ShellMainDelegate::RunProcess()
#22 0x7fc6fe825eec content::RunNamedProcessTypeMain()
#23 0x7fc6fe82604a content::ContentMainRunnerImpl::Run()
#24 0x7f5d605ca491 content::ContentMain()
#25 0x000000444b6a main
```

* Onscreen GLES2Decoder, offscreen surface
** Render process : for child compositor
** Can be surfaceless but don't have default FBO in GLES2Decoder. WHY?
** For some reason, each render process creates two?
```
#1 0x7ff974e13ff6 content::CommandBufferProxyImpl::Initialize()
#2 0x7ff974e29835 content::WebGraphicsContext3DCommandBufferImpl::InitializeCommandBuffer()
#3 0x7ff974e2a72a content::WebGraphicsContext3DCommandBufferImpl::CreateContext()
#4 0x7ff974e2a837 content::WebGraphicsContext3DCommandBufferImpl::MaybeInitializeGL()
#5 0x7ff974e2ac03 content::WebGraphicsContext3DCommandBufferImpl::InitializeOnCurrentThread()
#6 0x7ff974e169c1 content::ContextProviderCommandBuffer::BindToCurrentThread()
#7 0x7ff975fc39ad cc::OutputSurface::BindToClient()
#8 0x7ff974e933b7 content::CompositorOutputSurface::BindToClient()
#9 0x7ff976049815 cc::LayerTreeHostImpl::InitializeRenderer()
#10 0x7ff97606862d cc::ThreadProxy::InitializeOutputSurfaceOnImplThread()
#11 0x7ff97606be08 base::internal::Invoker<>::Run()
#12 0x7ff9768062a7 base::debug::TaskAnnotator::RunTask()
#13 0x7ff9768305a7 base::MessageLoop::RunTask()
#14 0x7ff9768308e1 base::MessageLoop::DeferOrRunPendingTask()
#15 0x7ff976830c6a base::MessageLoop::DoWork()
#16 0x7ff976831369 base::MessagePumpDefault::Run()
#17 0x7ff97684c078 base::RunLoop::Run()
#18 0x7ff97682d265 base::MessageLoop::Run()
#19 0x7ff9768700b9 base::Thread::ThreadMain()
#20 0x7ff97686b5b0 base::(anonymous namespace)::ThreadFunc()
#21 0x7ff9710370a5 start_thread
#22 0x7ff970d63cfd clone
```


* Offscreen GLES2Decoder, offscreen surface
** Chile process : for WebGL, peppy
** Can be surfaceless and have default FBO in GLES2Decoder.
```
#1 0x7fe800a16ff6 content::CommandBufferProxyImpl::Initialize()
#2 0x7fe800a2c835 content::WebGraphicsContext3DCommandBufferImpl::InitializeCommandBuffer()
#3 0x7fe800a2d72a content::WebGraphicsContext3DCommandBufferImpl::CreateContext()
#4 0x7fe800a2d837 content::WebGraphicsContext3DCommandBufferImpl::MaybeInitializeGL()
#5 0x7fe800a2dc03 content::WebGraphicsContext3DCommandBufferImpl::InitializeOnCurrentThread()
#6 0x7fe800b2996f content::RendererBlinkPlatformImpl::createOffscreenGraphicsContext3D()
#7 0x7fe7ff0a127e blink::WebGLRenderingContextBase::createWebGraphicsContext3D()
#8 0x7fe7ff09fc50 blink::WebGLRenderingContext::create()
#9 0x7fe7feff736c blink::HTMLCanvasElement::getContext()
#10 0x7fe7feff74cb blink::HTMLCanvasElement::getContext()
#11 0x7fe7fecb20ac blink::HTMLCanvasElementV8Internal::getContextMethodCallback()
#12 0x7fe802d76769 v8::internal::FunctionCallbackArguments::Call()
#13 0x7fe802d993b5 v8::internal::HandleApiCallHelper<>()
#14 0x7fe802d99739 v8::internal::Builtin_HandleApiCall()
#15 0x1a7afd708a3b <unknown>
```