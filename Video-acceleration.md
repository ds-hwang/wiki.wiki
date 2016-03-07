# Class diagram
![](https://lh5.googleusercontent.com/AvKsmAQ2zo1X-40GA1d8e9Nb5o5Qn5IGGcytXaDPuYWgS-RY_V9SOzNdbFnZ0jnywb99m821436KnMXo5Z5G8xTMiHMgvebU1qwt7cHa3upPERKUj7ogrqX8)

![StreamTexture creation](https://raw.github.com/ds-hwang/wiki/master/Video-acceleration/HTMLVideoArchAndroid_New.png)
* [StreamTexture does not display in ubercomp](https://code.google.com/p/chromium/issues/detail?id=282700)

## Android class relationship
* Browser process
 * MediaPlayerBridge -(own)> BrowserMediaPlayerManager(IPC) -(own)> MediaResourceGetterImpl -(jni)> MediaResourceGetter.java
 * i.e. MediaPlayerBridge::ExtractMediaMetadata() -(MediaResourceGetterImpl)> MediaResourceGetter::extractMediaMetadata() ~> MediaPlayerBridge::OnMediaMetadataExtracted() -> BrowserMediaPlayerManager::OnMediaMetadataChanged()
* Render process
 * RendererMediaPlayerManager(IPC) -(own)> WebMediaPlayerAndroid
 * i.e. RendererMediaPlayerManager::OnMediaMetadataChanged() -> WebMediaPlayerAndroid::OnMediaMetadataChanged()


# Initialization
* Intel gpu uses libva, so you need to install libva-intel*

## render process and gpu process handshake
* blink thread in render process
```
media::Pipeline::Start()
content::WebMediaPlayerImpl::StartPipeline()
content::WebMediaPlayerImpl::DataSourceInitialized()
content::BufferedDataSource::StartCallback()
content::BufferedResourceLoader::DoneStart()
content::BufferedResourceLoader::didReceiveResponse()
blink::AssociatedURLLoader::ClientAdapter::didReceiveResponse()
WebCore::DocumentThreadableLoader::didReceiveResponse()
WebCore::RawResource::responseReceived()
WebCore::ResourceLoader::didReceiveResponse()
webkit_glue::WebURLLoaderImpl::Context::OnReceivedResponse()
content::ResourceDispatcher::OnReceivedResponse()
content::ResourceDispatcher::DispatchMessage()
_ZN7content18ResourceDispatcher17OnMessageReceivedERKN3IPC7MessageE.part.123
content::ChildThread::OnMessageReceived()
IPC::ChannelProxy::Context::OnDispatchMessage()
base::MessageLoop::RunTask()
base::MessageLoop::DeferOrRunPendingTask()
base::MessageLoop::DoWork()
base::MessagePumpDefault::Run()
base::MessageLoop::RunHandler()
base::RunLoop::Run()
base::MessageLoop::Run()
content::RendererMain()
content::RunZygote()
content::RunNamedProcessTypeMain()
content::ContentMainRunnerImpl::Run()
content::ContentMain()
main
__libc_start_main
```

* media thread in render process
 * NOTE: media::GpuVideoDecoder::Initialize() checks profiles
```
content::GpuVideoDecodeAcceleratorHost::GpuVideoDecodeAcceleratorHost()
content::CommandBufferProxyImpl::CreateVideoDecoder() // Send GpuCommandBufferMsg_CreateVideoDecoder to gpu process
content::GpuChannelHost::CreateVideoDecoder()
content::RendererGpuVideoAcceleratorFactories::CreateVideoDecodeAccelerator()
media::GpuVideoDecoder::Initialize() // own vda_ as GpuVideoDecodeAcceleratorHost
media::DecoderStreamTraits<>::InitializeDecoder()
media::DecoderSelector<>::InitializeDecoder()
media::DecoderSelector<>::SelectDecoder()
media::DecoderStream<>::SelectDecoder()
media::DecoderStream<>::Initialize()
media::VideoRendererImpl::Initialize()
media::RendererImpl::InitializeVideoRenderer()
media::RendererImpl::OnAudioRendererInitializeDone()
media::RendererImpl::Initialize()
media::Pipeline::InitializeRenderer()
media::Pipeline::StateTransitionTask()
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

* gpu process
```
content::VaapiWrapper::Initialize()
content::VaapiWrapper::Create()
content::VaapiVideoDecodeAccelerator::Initialize()
content::GpuVideoDecodeAccelerator::Initialize()
content::GpuCommandBufferStub::OnCreateVideoDecoder()
content::GpuCommandBufferStub::OnMessageReceived()
content::MessageRouter::RouteMessage()
content::GpuChannel::HandleMessage()
base::MessageLoop::RunTask()
base::MessageLoop::DeferOrRunPendingTask()
base::MessageLoop::DoWork()
base::MessagePumpDefault::Run()
base::MessageLoop::RunHandler()
base::RunLoop::Run()
base::MessageLoop::Run()
content::GpuMain()
content::RunNamedProcessTypeMain()
content::ContentMainRunnerImpl::Run()
content::ContentMain()
main
__libc_start_main
```

## Creation of WebMediaPlayer
```
#1 0x7fe6ff1a2f8e content::WebMediaPlayerImpl::WebMediaPlayerImpl()
#2 0x7fe6ff2342d2 content::RenderViewImpl::CreateMediaPlayer()
#3 0x7fe6ff20601d content::RenderFrameImpl::createMediaPlayer()
#4 0x7fe70024e4b8 blink::WebMediaPlayerClientImpl::load()
#5 0x7fe700d686fc WebCore::HTMLMediaElement::loadResource()
#6 0x7fe700d68bba WebCore::HTMLMediaElement::selectMediaResource()
#7 0x7fe700d68d7a WebCore::HTMLMediaElement::loadInternal()
#8 0x7fe700d68e6b WebCore::HTMLMediaElement::loadTimerFired()
#9 0x7fe703d7c6d9 WebCore::ThreadTimers::sharedTimerFiredInternal()
#10 0x7fe703d7c882 WebCore::ThreadTimers::sharedTimerFired()
#11 0x7fe7034f38d1 base::Timer::RunScheduledTask()
...
#24 0x7fe704c40c08 ChromeMain
```

# GpuVideoDecodeAccelerator::GetCapabilities()
* GPU process
```
#1 0x7f98239352ec content::VaapiWrapper::GetSupportedProfileInfosForCodecModeInternal()
#2 0x7f982393a1d1 content::VaapiWrapper::LazyProfileInfos::LazyProfileInfos()
#3 0x7f9823934d75 content::VaapiWrapper::GetSupportedDecodeProfiles()
#4 0x7f982392ba89 content::VaapiVideoDecodeAccelerator::GetSupportedProfiles()
#5 0x7f98238eeeaa content::GpuVideoDecodeAccelerator::GetCapabilities()
#6 0x7f98236fa10b content::GpuMain()
#7 0x7f982438cbfb content::RunNamedProcessTypeMain()
#8 0x7f982438d62b content::ContentMainRunnerImpl::Run()
#9 0x7f982438c183 content::ContentMain()
#10 0x56342e034e0a ChromeMain
#11 0x7f981c369a40 __libc_start_main
#12 0x56342e034ce1 <unknown>
```

* Renderer
 * GpuVideoDecoder::Initialize() checks the profiles


# Frame delivery
```
// decode on video thread
media::GpuVideoDecoder::Decode()
media::DecoderStream<>::Decode()
media::DecoderStream<>::OnBufferReady()
base::internal::Invoker<>::Run()
base::MessageLoop::RunTask()
...
clone

// didDecode on video thread
media::GpuVideoDecoder::EnqueueFrameAndTriggerFrameDelivery() -> call DecoderStream<>::OnDecodeOutputReady()
media::GpuVideoDecoder::PictureReady()
content::GpuVideoDecodeAcceleratorHost::OnPictureReady()
content::GpuVideoDecodeAcceleratorHost::OnMessageReceived()
base::MessageLoop::RunTask()
...
clone

// First frame on video thread
content::VideoFrameCompositor::Internal::UpdateCurrentFrame()
content::WebMediaPlayerImpl::FrameReady()
media::VideoRendererImpl::PaintNextReadyFrame_Locked()
media::VideoRendererImpl::TransitionToPrerolled_Locked()
media::VideoRendererImpl::FrameReady()
media::DecoderStream<>::SatisfyRead()
media::DecoderStream<>::OnDecodeOutputReady()
base::internal::Invoker<>::Run()
...
clone

// Next frame on video thread
content::VideoFrameCompositor::Internal::UpdateCurrentFrame()
content::WebMediaPlayerImpl::FrameReady()
media::VideoRendererImpl::PaintNextReadyFrame_Locked()
media::VideoRendererImpl::ThreadMain()
base::(anonymous namespace)::ThreadFunc()
start_thread
clone
```

# Enable Intel hw video acceleration
* `> sudo apt-get install libva*`
* `export GYP_DEFINES='proprietary_codecs=1 ffmpeg_branding=Chrome'`
* apply [this CL](https://codereview.chromium.org/1743543004/)

# Reference
* [Video & compositor](http://www.chromium.org/developers/design-documents/video-playback-and-compositor)
* [Media](http://www.chromium.org/audio-video)
* [Video](http://www.chromium.org/developers/design-documents/video)
* [LinuxHWVideoDecode](https://code.google.com/p/chromium/wiki/LinuxHWVideoDecode)