# Class diagram
![](https://lh5.googleusercontent.com/AvKsmAQ2zo1X-40GA1d8e9Nb5o5Qn5IGGcytXaDPuYWgS-RY_V9SOzNdbFnZ0jnywb99m821436KnMXo5Z5G8xTMiHMgvebU1qwt7cHa3upPERKUj7ogrqX8)

![StreamTexture creation](https://raw.github.com/ds-hwang/wiki/master/Video-acceleration/HTMLVideoArchAndroid_New.png)
* [StreamTexture does not display in ubercomp](https://code.google.com/p/chromium/issues/detail?id=282700)

## GPU decoder class diagram
* [key CL](https://chromium-review.googlesource.com/c/chromium/src/+/947545)
```
For VaapiVDA, the relationship is:

   CodecPicture
         ^    |
	 |     -[owns] -> common Picture metadata
      [is a]
	 |
{H264,VP8,VP9}Picture
         ^    |
	 |     -[owns] -> H264/VP8/VP9-specific metadata
      [is a]
	 |
Vaapi{H624,VP8,VP9}Picture
              |
	       -[owns] -> platform-specific metadata(VASurface)
```

## Android class relationship
* Browser process
 * MediaPlayerBridge -(own)> BrowserMediaPlayerManager(IPC) -(own)> MediaResourceGetterImpl -(jni)> MediaResourceGetter.java
 * i.e. MediaPlayerBridge::ExtractMediaMetadata() -(MediaResourceGetterImpl)> MediaResourceGetter::extractMediaMetadata() ~> MediaPlayerBridge::OnMediaMetadataExtracted() -> BrowserMediaPlayerManager::OnMediaMetadataChanged()
* Render process
 * RendererMediaPlayerManager(IPC) -(own)> WebMediaPlayerAndroid
 * i.e. RendererMediaPlayerManager::OnMediaMetadataChanged() -> WebMediaPlayerAndroid::OnMediaMetadataChanged()


# Intel ChromeOS status
| | <Gen7.5 (HSW) | Gen8 (BDW, BSW) | >Gen9 (SKL)|
|---|---|---|---|
|**mp4** (H.264)|libva (GPU)|libva (GPU)|libva (GPU)|
|**vp8**|libvpx|libva (GPU)|libva (GPU)|
|**vp9** (Youtube default)|libvpx|libvpx|hybrid video driver (GPU)|
|**ogg**|ffmpeg|ffmpeg|ffmpeg|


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


# Software decode on GpuMemoryBufferVideoFramePool
* cc kick media thread
```
see media::VideoRendererImpl::Render(), which trigger media::VideoRendererImpl::AttemptRead()
```

* request to decode in media thread
```
#1 0x7fdb4a66c987 media::DecoderStream<>::Read()
#2 0x7fdb4a6c5a8d media::VideoRendererImpl::AttemptRead_Locked()
#3 0x7fdb4a6c7098 media::VideoRendererImpl::AttemptRead()
#4 0x7ff13f999cbc base::internal::Invoker<base::IndexSequence<0ul>, base::internal::BindState<base::internal::RunnableAdapter<void (media::DecoderStream<(media::DemuxerStream::Type)1>::*)()>, void (media::DecoderStream<(media::DemuxerStream::Type)1>*), base::WeakPtr<media::DecoderStream<(media::DemuxerStream::Type)1> > >, base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void (media::DecoderStream<(media::DemuxerStream::Type)1>::*)()> >, void ()>::Run(base::internal::BindStateBase*)
#5 0x7ff1437077ec base::debug::TaskAnnotator::RunTask()
```

* ffmpeg decode in media thread
```
#1 0x7f1dc9aa5f56 media::FFmpegVideoDecoder::Decode()
#2 0x7f1dc9a3955e media::DecoderStream<>::Decode()
#3 0x7f1dc9a3a304 media::DecoderStream<>::OnBufferReady()
#4 0x7f1dc9a3df6b base::internal::Invoker<base::IndexSequence<0ul>, base::internal::BindState<base::internal::RunnableAdapter<void (media::DecoderStream<(media::DemuxerStream::Type)1>::*)(media::DemuxerStream::Status, scoped_refptr<media::DecoderBuffer> const&)>, void (media::DecoderStream<(media::DemuxerStream::Type)1>*, media::DemuxerStream::Status, scoped_refptr<media::DecoderBuffer> const&), base::WeakPtr<media::DecoderStream<(media::DemuxerStream::Type)1> > >, base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void (media::DecoderStream<(media::DemuxerStream::Type)1>::*)(media::DemuxerStream::Status, scoped_refptr<media::DecoderBuffer> const&)> >, void (media::DemuxerStream::Status, scoped_refptr<media::DecoderBuffer> const&)>::Run(base::internal::BindStateBase*, media::DemuxerStream::Status&&, scoped_refptr<media::DecoderBuffer> const&)
#5 0x7f1dc9a34037 base::internal::Invoker<base::IndexSequence<0ul, 1ul>, base::internal::BindState<base::Callback<void (media::DemuxerStream::Status, scoped_refptr<media::DecoderBuffer> const&), (base::internal::CopyMode)1>, void (media::DemuxerStream::Status, scoped_refptr<media::DecoderBuffer> const&), media::DemuxerStream::Status&, scoped_refptr<media::DecoderBuffer> const&>, base::internal::InvokeHelper<false, void, base::Callback<void (media::DemuxerStream::Status, scoped_refptr<media::DecoderBuffer> const&), (base::internal::CopyMode)1> >, void ()>::Run(base::internal::BindStateBase*)
#6 0x7f1dcd7ab7ec base::debug::TaskAnnotator::RunTask()

```

* request to copy decoded frame on GMB in media thread
```
#1 0x7f9075c48030 media::GpuMemoryBufferVideoFramePool::PoolImpl::CreateHardwareFrame()
#2 0x7f9075c4b3b8 media::GpuMemoryBufferVideoFramePool::MaybeCreateHardwareFrame()
#3 0x7f9075c46491 media::VideoRendererImpl::FrameReadyForCopyingToGpuMemoryBuffers()
#4 0x7f9075bf1ecb base::internal::Invoker<base::IndexSequence<0ul>, base::internal::BindState<base::internal::RunnableAdapter<void (media::DecoderStream<(media::DemuxerStream::Type)1>::*)(media::DemuxerStream::Status, scoped_refptr<media::DecoderBuffer> const&)>, void (media::DecoderStream<(media::DemuxerStream::Type)1>*, media::DemuxerStream::Status, scoped_refptr<media::DecoderBuffer> const&), base::WeakPtr<media::DecoderStream<(media::DemuxerStream::Type)1> > >, base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void (media::DecoderStream<(media::DemuxerStream::Type)1>::*)(media::DemuxerStream::Status, scoped_refptr<media::DecoderBuffer> const&)> >, void (media::DemuxerStream::Status, scoped_refptr<media::DecoderBuffer> const&)>::Run(base::internal::BindStateBase*, media::DemuxerStream::Status&&, scoped_refptr<media::DecoderBuffer> const&)
#5 0x7f9075bf1b37 base::internal::Invoker<base::IndexSequence<0ul, 1ul>, base::internal::BindState<base::Callback<void (media::DecoderStream<(media::DemuxerStream::Type)1>::Status, scoped_refptr<media::AudioBuffer> const&), (base::internal::CopyMode)1>, void (media::DecoderStream<(media::DemuxerStream::Type)1>::Status, scoped_refptr<media::AudioBuffer> const&), media::DecoderStream<(media::DemuxerStream::Type)1>::Status, scoped_refptr<media::AudioBuffer>&>, base::internal::InvokeHelper<false, void, base::Callback<void (media::DecoderStream<(media::DemuxerStream::Type)1>::Status, scoped_refptr<media::AudioBuffer> const&), (base::internal::CopyMode)1> >, void ()>::Run(base::internal::BindStateBase*)
#6 0x7f90799607ec base::debug::TaskAnnotator::RunTask()
```

* worker thread copy frame on GMB
```
#1 0x7fcb2bf378ba media::GpuMemoryBufferVideoFramePool::PoolImpl::CopyVideoFrameToGpuMemoryBuffers()
#2 0x7fcb2bf3a570 base::internal::Invoker<base::IndexSequence<0ul, 1ul, 2ul, 3ul>, base::internal::BindState<base::internal::RunnableAdapter<void (media::GpuMemoryBufferVideoFramePool::PoolImpl::*)(scoped_refptr<media::VideoFrame> const&, media::GpuMemoryBufferVideoFramePool::PoolImpl::FrameResources*, base::Callback<void (scoped_refptr<media::VideoFrame> const&), (base::internal::CopyMode)1> const&)>, void (media::GpuMemoryBufferVideoFramePool::PoolImpl*, scoped_refptr<media::VideoFrame> const&, media::GpuMemoryBufferVideoFramePool::PoolImpl::FrameResources*, base::Callback<void (scoped_refptr<media::VideoFrame> const&), (base::internal::CopyMode)1> const&), media::GpuMemoryBufferVideoFramePool::PoolImpl*, scoped_refptr<media::VideoFrame> const&, media::GpuMemoryBufferVideoFramePool::PoolImpl::FrameResources*&, base::Callback<void (scoped_refptr<media::VideoFrame> const&), (base::internal::CopyMode)1> const&>, base::internal::InvokeHelper<false, void, base::internal::RunnableAdapter<void (media::GpuMemoryBufferVideoFramePool::PoolImpl::*)(scoped_refptr<media::VideoFrame> const&, media::GpuMemoryBufferVideoFramePool::PoolImpl::FrameResources*, base::Callback<void (scoped_refptr<media::VideoFrame> const&), (base::internal::CopyMode)1> const&)> >, void ()>::Run(base::internal::BindStateBase*)
#3 0x7fcb2ddd016b content::RasterWorkerPool::ClosureTask::RunOnWorkerThread()
#4 0x7fcb2ddcffaf content::RasterWorkerPool::RunTaskInCategoryWithLockAcquired()
#5 0x7fcb2ddceedc content::RasterWorkerPool::Run()

#1 0x7fcb2bf382bd media::GpuMemoryBufferVideoFramePool::PoolImpl::OnCopiesDone() -> BindAndCreateMailboxesHardwareFrameResources()
#2 0x7fcb2bf3a570 base::internal::Invoker<base::IndexSequence<0ul, 1ul, 2ul, 3ul>, base::internal::BindState<base::internal::RunnableAdapter<void (media::GpuMemoryBufferVideoFramePool::PoolImpl::*)(scoped_refptr<media::VideoFrame> const&, media::GpuMemoryBufferVideoFramePool::PoolImpl::FrameResources*, base::Callback<void (scoped_refptr<media::VideoFrame> const&), (base::internal::CopyMode)1> const&)>, void (media::GpuMemoryBufferVideoFramePool::PoolImpl*, scoped_refptr<media::VideoFrame> const&, media::GpuMemoryBufferVideoFramePool::PoolImpl::FrameResources*, base::Callback<void (scoped_refptr<media::VideoFrame> const&), (base::internal::CopyMode)1> const&), media::GpuMemoryBufferVideoFramePool::PoolImpl*, scoped_refptr<media::VideoFrame> const&, media::GpuMemoryBufferVideoFramePool::PoolImpl::FrameResources*&, base::Callback<void (scoped_refptr<media::VideoFrame> const&), (base::internal::CopyMode)1> const&>, base::internal::InvokeHelper<false, void, base::internal::RunnableAdapter<void (media::GpuMemoryBufferVideoFramePool::PoolImpl::*)(scoped_refptr<media::VideoFrame> const&, media::GpuMemoryBufferVideoFramePool::PoolImpl::FrameResources*, base::Callback<void (scoped_refptr<media::VideoFrame> const&), (base::internal::CopyMode)1> const&)> >, void ()>::Run(base::internal::BindStateBase*)
#3 0x7fcb2fc46427 (anonymous namespace)::BarrierInfo::Run()
#4 0x7fcb2bf3902f media::(anonymous namespace)::CopyRowsToI420Buffer()
#5 0x7fcb2bf3a5e0 base::internal::Invoker<base::IndexSequence<0ul, 1ul, 2ul, 3ul, 4ul, 5ul, 6ul, 7ul>, base::internal::BindState<base::internal::RunnableAdapter<void (*)(int, int, int, unsigned char const*, int, unsigned char*, int, base::Callback<void (), (base::internal::CopyMode)1> const&)>, void (int, int, int, unsigned char const*, int, unsigned char*, int, base::Callback<void (), (base::internal::CopyMode)1> const&), int&, int const&, int const&, unsigned char*, int, unsigned char*, int, base::Callback<void (), (base::internal::CopyMode)1> const&>, base::internal::InvokeHelper<false, void, base::internal::RunnableAdapter<void (*)(int, int, int, unsigned char const*, int, unsigned char*, int, base::Callback<void (), (base::internal::CopyMode)1> const&)> >, void ()>::Run(base::internal::BindStateBase*)
#6 0x7fcb2ddd016b content::RasterWorkerPool::ClosureTask::RunOnWorkerThread()
#7 0x7fcb2ddcffaf content::RasterWorkerPool::RunTaskInCategoryWithLockAcquired()
#8 0x7fcb2ddceedc content::RasterWorkerPool::Run()
```

* enqueue in media thread
```
#1 0x7f085703c14c media::VideoRendererAlgorithm::EnqueueFrame()
#2 0x7f085705eba5 media::VideoRendererImpl::AddReadyFrame_Locked()
#3 0x7f085705e967 media::VideoRendererImpl::FrameReady()
#4 0x7f085705f0b8 base::internal::Invoker<base::IndexSequence<0ul, 1ul, 2ul>, base::internal::BindState<base::internal::RunnableAdapter<void (media::VideoRendererImpl::*)(unsigned int, media::DecoderStream<(media::DemuxerStream::Type)2>::Status, scoped_refptr<media::VideoFrame> const&)>, void (media::VideoRendererImpl*, unsigned int, media::DecoderStream<(media::DemuxerStream::Type)2>::Status, scoped_refptr<media::VideoFrame> const&), base::WeakPtr<media::VideoRendererImpl>, unsigned int&, media::DecoderStream<(media::DemuxerStream::Type)2>::Status&>, base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void (media::VideoRendererImpl::*)(unsigned int, media::DecoderStream<(media::DemuxerStream::Type)2>::Status, scoped_refptr<media::VideoFrame> const&)> >, void (scoped_refptr<media::VideoFrame> const&)>::Run(base::internal::BindStateBase*, scoped_refptr<media::VideoFrame> const&)
#5 0x7f0857061afb media::GpuMemoryBufferVideoFramePool::PoolImpl::BindAndCreateMailboxesHardwareFrameResources()
#6 0x7f0857063370 base::internal::Invoker<base::IndexSequence<0ul, 1ul, 2ul, 3ul>, base::internal::BindState<base::internal::RunnableAdapter<void (media::GpuMemoryBufferVideoFramePool::PoolImpl::*)(scoped_refptr<media::VideoFrame> const&, media::GpuMemoryBufferVideoFramePool::PoolImpl::FrameResources*, base::Callback<void (scoped_refptr<media::VideoFrame> const&), (base::internal::CopyMode)1> const&)>, void (media::GpuMemoryBufferVideoFramePool::PoolImpl*, scoped_refptr<media::VideoFrame> const&, media::GpuMemoryBufferVideoFramePool::PoolImpl::FrameResources*, base::Callback<void (scoped_refptr<media::VideoFrame> const&), (base::internal::CopyMode)1> const&), media::GpuMemoryBufferVideoFramePool::PoolImpl*, scoped_refptr<media::VideoFrame> const&, media::GpuMemoryBufferVideoFramePool::PoolImpl::FrameResources*&, base::Callback<void (scoped_refptr<media::VideoFrame> const&), (base::internal::CopyMode)1> const&>, base::internal::InvokeHelper<false, void, base::internal::RunnableAdapter<void (media::GpuMemoryBufferVideoFramePool::PoolImpl::*)(scoped_refptr<media::VideoFrame> const&, media::GpuMemoryBufferVideoFramePool::PoolImpl::FrameResources*, base::Callback<void (scoped_refptr<media::VideoFrame> const&), (base::internal::CopyMode)1> const&)> >, void ()>::Run(base::internal::BindStateBase*)
#7 0x7f085ad777ec base::debug::TaskAnnotator::RunTask()
```

* CC get the frame
```
#1 0x7fd964f52c77 media::VideoRendererAlgorithm::Render()
#2 0x7fd964f764cb media::VideoRendererImpl::Render()
#3 0x7fd964f76f71 media::VideoRendererImpl::Render()
#4 0x7fd95ea02cb5 media::VideoFrameCompositor::CallRender() -> VideoFrameCompositor::ProcessNewFrame()
#5 0x7fd95ea02e15 media::VideoFrameCompositor::UpdateCurrentFrame()
#6 0x7fd964104fa5 cc::VideoFrameProviderClientImpl::OnBeginFrame()
#7 0x7fd9641c5c9c cc::LayerTreeHostImpl::WillBeginImplFrame()
#8 0x7fd9641f410f cc::ProxyImpl::WillBeginImplFrame()
#9 0x7fd964186b15 cc::Scheduler::BeginImplFrame()
#10 0x7fd9641861d6 cc::Scheduler::BeginImplFrameWithDeadline()
#11 0x7fd96418371c cc::Scheduler::BeginRetroFrame()
#12 0x7fd9640da5ac base::internal::Invoker<base::IndexSequence<0ul>, base::internal::BindState<base::internal::RunnableAdapter<void (cc::ScrollbarAnimationController::*)()>, void (cc::ScrollbarAnimationController*), base::WeakPtr<cc::ScrollbarAnimationController> >, base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void (cc::ScrollbarAnimationController::*)()> >, void ()>::Run(base::internal::BindStateBase*)
#13 0x7fd9640da5ac base::internal::Invoker<base::IndexSequence<0ul>, base::internal::BindState<base::internal::RunnableAdapter<void (cc::ScrollbarAnimationController::*)()>, void (cc::ScrollbarAnimationController*), base::WeakPtr<cc::ScrollbarAnimationController> >, base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void (cc::ScrollbarAnimationController::*)()> >, void ()>::Run(base::internal::BindStateBase*)
#14 0x7fd968c907ec base::debug::TaskAnnotator::RunTask()

```

## VideoFrame creation
* FFmpeg: mp4, ogg
```
#1 0x7f878a6eddbe media::VideoFramePool::PoolImpl::CreateFrame()
#2 0x7f878a6ee379 media::VideoFramePool::CreateFrame()
#3 0x7f87888c7fd6 media::FFmpegVideoDecoder::GetVideoBuffer()
#4 0x7f87824907d2 ff_get_buffer
#5 0x7f87824a4d1c ff_thread_decode_frame
#6 0x7f8782492e17 avcodec_decode_video2
#7 0x7f87888c8bf1 media::FFmpegVideoDecoder::FFmpegDecode()
#8 0x7f87888c89e3 media::FFmpegVideoDecoder::Decode()
#9 0x7f878885b5ae media::DecoderStream<>::Decode()
#10 0x7f878885c354 media::DecoderStream<>::OnBufferReady()
...
```

* VPX: vp8
```
#1 0x7f878a6eddbe media::VideoFramePool::PoolImpl::CreateFrame()
#2 0x7f878a6ee379 media::VideoFramePool::CreateFrame()
#3 0x7f87888cc349 media::VpxVideoDecoder::CopyVpxImageToVideoFrame()
#4 0x7f87888cadbb media::VpxVideoDecoder::VpxDecode()
#5 0x7f87888caa5b media::VpxVideoDecoder::DecodeBuffer()
#6 0x7f87888cb62d media::VpxVideoDecoder::Decode()
#7 0x7f878885b5ae media::DecoderStream<>::Decode()
#8 0x7f878885c354 media::DecoderStream<>::OnBufferReady()
...
``` 

* VPX: vp9
```
#6 0x7f3a3f149bb2 media::VpxVideoDecoder::MemoryPool::GetVP9FrameBuffer()
#7 0x7f3a3f279b6b vpx_realloc_frame_buffer
#8 0x7f3a3f264ece setup_frame_size
#9 0x7f3a3f261ab0 vp9_decode_frame
#10 0x7f3a3f26c2f7 vp9_receive_compressed_data
#11 0x7f3a3f271f76 frame_worker_hook
#12 0x7f3a3f27a7d7 execute
#13 0x7f3a3f271e66 decode_one
#14 0x7f3a3f270957 decoder_decode
#15 0x7f3a3f2722c8 vpx_codec_decode
#16 0x7f3a3f14ad79 media::VpxVideoDecoder::VpxDecode()
#17 0x7f3a3f14aa9b media::VpxVideoDecoder::DecodeBuffer()
#18 0x7f3a3f14b66d media::VpxVideoDecoder::Decode()
#19 0x7f3a3f0db5ae media::DecoderStream<>::Decode()
#20 0x7f3a3f0dc354 media::DecoderStream<>::OnBufferReady()
...
```

# GPU Frame delivery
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

# Metadata delivery
* media thread
```
#2 0x7f67ee6ba1b6 media::PipelineImpl::RendererWrapper::OnVideoOpacityChange()
#3 0x7f67ee601eb0 media::RendererImpl::OnVideoOpacityChange()
#4 0x7f67ee602050 media::RendererImpl::RendererClientInternal::OnVideoOpacityChange()
#5 0x7f67ee60be63 media::VideoRendererImpl::CheckForMetadataChanges()

#6 0x7f67ee60bb09 media::VideoRendererImpl::FrameReady()
#7 0x7f67ee589b99 void base::internal::FunctorTraits<void (media::DecoderStream)>()
#8 0x7f67ee6109ee media::GpuMemoryBufferVideoFramePool::PoolImpl::BindAndCreateMailboxesHardwareFrameResources()
#9 0x7f67ee612ab9 base::internal::Invoker<base::internal::BindState<void (media::GpuMemoryBufferVideoFramePool::PoolImpl::*)>()
#10 0x7f67f1f0a1ae base::debug::TaskAnnotator::RunTask()
...
#17 0x7f67f1fae457 base::Thread::ThreadMain()

or GPU path

#7 0x7f2f1b8ad490 media::VideoRendererImpl::FrameReady()
#8 0x7f2f1b8aeb4e media::GpuMemoryBufferVideoFramePool::PoolImpl::CreateHardwareFrame()
#9 0x7f2f1b8ad115 media::VideoRendererImpl::FrameReadyForCopyingToGpuMemoryBuffers()
#10 0x7f2f1b85ee63 media::DecoderStream<>::OnDecodeOutputReady()
#11 0x7f2f1b87099d media::GpuVideoDecoder::PictureReady()
#12 0x7f2f1c5a451a media::GpuVideoDecodeAcceleratorHost::OnPictureReady()
#13 0x7f2f1c5a435e bool IPC::MessageT<AcceleratedVideoDecoderHostMsg_PictureReady>::Dispatch<media::GpuVideoDecodeAcceleratorHost>
#14 0x7f2f1c5a3c16 media::GpuVideoDecodeAcceleratorHost::OnMessageReceived()
#15 0x7f2f1ed3a738 base::debug::TaskAnnotator::RunTask()
...
#22 0x7f2f1edb8cdd base::Thread::ThreadMain()
```

* main thread
```
#2 0x7fead0f439e0 media::WebMediaPlayerImpl::OnVideoOpacityChange()
#3 0x7fead89cf401 media::PipelineImpl::OnVideoOpacityChange()
#4 0x7fead888e705 void base::internal::FunctorTraits<void (media::DecoderSelector)>()
#5 0x7feadc21f1ae base::debug::TaskAnnotator::RunTask()
#6 0x7fead61070a0 blink::scheduler::TaskQueueManager::ProcessTaskFromWorkQueue()
#7 0x7fead6105974 blink::scheduler::TaskQueueManager::DoWork()
#8 0x7fead61086cb void base::internal::InvokeHelper<true, void>::MakeItSo<void (blink::scheduler::TaskQueueManager::* const&)>()
#9 0x7feadc21f1ae base::debug::TaskAnnotator::RunTask()
...
#19 0x7feada18e640 content::ContentMain()
#20 0x55bfdb2bdf61 ChromeMain
```

# VAAPI decoder
* gpu media thread decodes video in the stack
```
[12287:12448:0410/205627.521192:ERROR:va_surface.cc(22)] ~VASurface stack:#0 0x584fba6aadbc base::debug::StackTrace::StackTrace()
#1 0x584fb80127ff media::VASurface::~VASurface()
#2 0x584fb8012a91 media::VaapiVP8Picture::~VaapiVP8Picture()
#3 0x584fb8010def media::VP8Decoder::RefreshReferenceFrames()
#4 0x584fb80109e9 media::VP8Decoder::DecodeAndOutputCurrentFrame() -> VaapiVP8Accelerator::SubmitDecode() ->VaapiVideoDecodeAccelerator::DecodeVASurface() -> VaapiWrapper::ExecuteAndDestroyPendingBuffers()
#5 0x584fb80104d0 media::VP8Decoder::Decode() -> VaapiVP8Accelerator::CreateVP8Picture() ->VaapiVideoDecodeAccelerator::CreateVASurface()
#6 0x584fb801fa87 media::VaapiVideoDecodeAccelerator::DecodeTask()
#7 0x584fba6ab70e base::debug::TaskAnnotator::RunTask()
#8 0x584fba777f96 base::internal::IncomingTaskQueue::RunTask()
...
#19 0x7b61b8ba9fad clone
```

* In addition, some highlights
```
#1 0x58955289dbfc media::VaapiPictureNativePixmap::DownloadFromSurface()
#2 0x589552889c7b media::VaapiVideoDecodeAccelerator::OutputPicture()
#3 0x58955288a2ac media::VaapiVideoDecodeAccelerator::TryOutputSurface()
#4 0x58955288de5d media::VaapiVideoDecodeAccelerator::VASurfaceReady()
#5 0x58955449416d base::debug::TaskAnnotator::RunTask()

#1 0x5a3208d2335f media::VaapiH264Picture::VaapiH264Picture()
#2 0x5a3208d23733 media::VaapiH264Accelerator::CreateH264Picture() -> VaapiVideoDecodeAccelerator::CreateVASurface()
#3 0x5a3208d1df09 media::H264Decoder::Decode()
#4 0x5a3208d2bf6d media::VaapiVideoDecodeAccelerator::DecodeTask()
#5 0x5a320a9351cd base::debug::TaskAnnotator::RunTask()

#2 0x5ca0b066a4f7 media::VaapiWrapper::Execute()
#3 0x5ca0b066a33c media::VaapiWrapper::ExecuteAndDestroyPendingBuffers()
#4 0x5ca0b065d3c3 media::VaapiVideoDecodeAccelerator::DecodeVASurface()
#5 0x5ca0b0652255 media::VaapiH264Accelerator::SubmitDecode()
#6 0x5ca0b064a83e media::H264Decoder::FinishPrevFrameIfPresent()
#7 0x5ca0b064bbe2 media::H264Decoder::Decode()
#8 0x5ca0b0659d8b media::VaapiVideoDecodeAccelerator::DecodeTask()
#9 0x5ca0b2222dcd base::debug::TaskAnnotator::RunTask()
...
#17 0x7d118dcaafad clone

#1 0x5608d681d074 media::VaapiVideoDecodeAccelerator::ReusePictureBuffer()
#2 0x5608da801eb9 media::GpuVideoDecodeAccelerator::OnReusePictureBuffer()
#3 0x5608da801d30 _ZN3IPC8MessageTI50AcceleratedVideoDecoderMsg_ReusePictureBuffer_MetaNSt3__15tupleIJiEEEvE8DispatchIN5media25GpuVideoDecodeAcceleratorES8_vMS8_FviEEEbPKNS_7MessageEPT_PT0_PT1_T2_
#4 0x5608da800b09 media::GpuVideoDecodeAccelerator::OnMessageReceived()
#5 0x5608dd2b103f IPC::MessageRouter::RouteMessage()
#6 0x5608dd36891e gpu::GpuChannel::HandleMessageHelper()
#7 0x5608dd366437 gpu::GpuChannel::HandleMessage()
#8 0x5608d614ce5d _ZN4base8internal7InvokerINS0_9BindStateIMN11google_apis13RequestSenderEFvRKNS_7WeakPtrINS3_29AuthenticatedRequestInterfaceEEEEJNS5_IS4_EES7_EEEFvvEE3RunEPNS0_13BindStateBaseE
#9 0x5608dd33146d gpu::Scheduler::RunNextTask()
#10 0x5608d61446f4 _ZN4base8internal7InvokerINS0_9BindStateIMN11google_apis19UrlFetchRequestBaseEFvvEJNS_7WeakPtrINS3_5drive30SingleBatchableDelegateRequestEEEEEEFvvEE3RunEPNS0_13BindStateBaseE
#11 0x5608d8e7498d base::debug::TaskAnnotator::RunTask()

#1 0x5608d6817394 media::VaapiVideoDecodeAccelerator::RecycleVASurfaceID()
#2 0x5608d650adac _ZN4base8internal7InvokerINS0_9BindStateIMN5media12PipelineImpl15RendererWrapperEFvNS3_14PipelineStatusEEJNS_7WeakPtrIS5_EEEEEFvS6_EE3RunEPNS0_13BindStateBaseES6_
#3 0x5608d6613ab4 _ZN4base8internal13FunctorTraitsINS_17RepeatingCallbackIFvN5media14PipelineStatusEEEEvE6InvokeIS6_JS4_EEEvOT_DpOT0_
#4 0x5608d8e7498d base::debug::TaskAnnotator::RunTask()

[10787:10787:0410/204811.350149:ERROR:va_surface.cc(22)] ~VASurface stack:#0 0x5831e6fd8dbc base::debug::StackTrace::StackTrace()
#1 0x5831e49407ff media::VASurface::~VASurface()
#2 0x5831e495346c base::internal::BindState<void (media::VaapiVideoDecodeAccelerator::*)(scoped_refptr<media::VASurface> const&, int, gfx::Rect, media::VaapiPicture*), base::WeakPtr<media::VaapiVideoDecodeAccelerator>, scoped_refptr<media::VASurface>, int, gfx::Rect>::Destroy(base::internal::BindStateBase const*)
#3 0x5831e6fd971a base::debug::TaskAnnotator::RunTask()
#4 0x5831e70a5f96 base::internal::IncomingTaskQueue::RunTask()
#18 0x5831e3f4bb59 _start

[10787:10787:0410/204811.692846:ERROR:va_surface.cc(22)] ~VASurface stack:#0 0x5831e6fd8dbc base::debug::StackTrace::StackTrace()
#1 0x5831e49407ff media::VASurface::~VASurface()
#2 0x5831e49688e4 media::VaapiPictureNativePixmap::~VaapiPictureNativePixmap()
#3 0x5831e4968e38 media::VaapiPictureNativePixmapOzone::~VaapiPictureNativePixmapOzone()
#4 0x5831e4968e6e media::VaapiPictureNativePixmapOzone::~VaapiPictureNativePixmapOzone()
#5 0x5831e43afd60 std::__1::__tree<>::destroy()
#6 0x5831e43afd3d std::__1::__tree<>::destroy()
#7 0x5831e43afd3d std::__1::__tree<>::destroy()
#8 0x5831e494b401 media::VaapiVideoDecodeAccelerator::~VaapiVideoDecodeAccelerator()
#9 0x5831e494b4fe media::VaapiVideoDecodeAccelerator::~VaapiVideoDecodeAccelerator()
#10 0x5831e495165c media::VaapiVideoDecodeAccelerator::Destroy()
#11 0x5831e89266c0 media::GpuVideoDecodeAccelerator::OnWillDestroyStub()
#12 0x5831e8925891 media::GpuVideoDecodeAccelerator::OnDestroy()
#13 0x5831e8925716 _ZN3IPC8MessageTI39AcceleratedVideoDecoderMsg_Destroy_MetaNSt3__15tupleIJEEEvE8DispatchIN5media25GpuVideoDecodeAcceleratorES8_vMS8_FvvEEEbPKNS_7MessageEPT_PT0_PT1_T2_
#14 0x5831e8923c75 media::GpuVideoDecodeAccelerator::OnMessageReceived()
#15 0x5831eb4c5acf IPC::MessageRouter::RouteMessage()
#16 0x5831eb57de0e gpu::GpuChannel::HandleMessageHelper()
#17 0x5831eb57b92a gpu::GpuChannel::HandleMessage()
#18 0x5831e4271aed _ZN4base8internal7InvokerINS0_9BindStateIMN11google_apis13RequestSenderEFvRKNS_7WeakPtrINS3_29AuthenticatedRequestInterfaceEEEEJNS5_IS4_EES7_EEEFvvEE3RunEPNS0_13BindStateBaseE
#19 0x5831eb5467e0 gpu::Scheduler::RunNextTask()
#20 0x5831e4269384 _ZN4base8internal7InvokerINS0_9BindStateIMN11google_apis19UrlFetchRequestBaseEFvvEJNS_7WeakPtrINS3_5drive30SingleBatchableDelegateRequestEEEEEEFvvEE3RunEPNS0_13BindStateBaseE
#21 0x5831e6fd970e base::debug::TaskAnnotator::RunTask()
#22 0x5831e70a5f96 base::internal::IncomingTaskQueue::RunTask()
#36 0x5831e3f4bb59 _start
```

## VLOG and DVLOG to show what's going on
* init
```
[1:25:0413/003157.580461:VERBOSE2:rtc_video_decoder.cc(147)] InitDecode
[1:25:0413/003157.580596:VERBOSE2:rtc_video_decoder.cc(277)] RegisterDecodeCompleteCallback
[1:25:0413/003157.580658:VERBOSE3:rtc_video_decoder.cc(165)] Decode
[1:25:0413/003157.580707:VERBOSE2:rtc_video_decoder.cc(205)] HDS Got new resolution=1280x720
[1:25:0413/003157.580772:VERBOSE2:rtc_video_decoder.cc(615)] SaveToPendingBuffers_Locked. pending_buffers size=0. decode_buffers_ size=0. available_shm size=0
[1:16:0413/003157.580787:VERBOSE2:rtc_video_decoder.cc(846)] CreateSHM. count=16, size=15896
[7660:7660:0413/003157.587375:VERBOSE4:vaapi_video_decode_accelerator.cc(445)] Decode(): Queueing new input buffer id: 0 size: 7948
[7660:7660:0413/003157.587473:VERBOSE4:vaapi_video_decode_accelerator.cc(260)] QueueInputBuffer(): Queueing new input buffer id: 0 size: 7948
[7660:8963:0413/003157.587610:VERBOSE4:vaapi_video_decode_accelerator.cc(337)] DecodeTask(): New |curr_input_buffer|, id 0 size: 7948B
[7660:8963:0413/003157.587657:VERBOSE4:vp8_decoder.cc(34)] New input stream id: 0 at: 0x7a4eda0e6000 size: 7948
[7660:8963:0413/003157.587720:VERBOSE4:vp8_parser.cc(868)] Control part size: 4159
[7660:8963:0413/003157.587734:VERBOSE4:vp8_parser.cc(870)] DCT part 0 size: 3779
[7660:8963:0413/003157.587756:VERBOSE4:vp8_parser.cc(77)] Frame parsed, start: 0x7a4eda0e6000, size: 7948, offsets: to first_part=10, to macroblock data (in bits)=525
[7660:8963:0413/003157.587784:VERBOSE4:vp8_decoder.cc(72)] id:0 keyframe:1 size:1280x720 show:1
[7660:8963:0413/003157.587804:VERBOSE2:vp8_decoder.cc(80)] HDS New resolution: 1280x720
[7660:8963:0413/003157.587822:VERBOSE2:vaapi_video_decode_accelerator.cc(351)] DecodeTask(): Decoder requesting a new set of surfaces
[7660:7660:0413/003157.587870:VERBOSE2:vaapi_wrapper.cc(772)] Destroying 0 surfaces
[7660:7660:0413/003157.587896:VERBOSE2:vaapi_video_decode_accelerator.cc(429)] TryFinishSurfaceSetChange(): Requesting 10 pictures of size: 1280x720
[1:16:0413/003157.588277:VERBOSE3:rtc_video_decoder.cc(308)] ProvidePictureBuffers. texture_target=36197
[7660:7660:0413/003157.589072:VERBOSE2:vaapi_wrapper.cc(730)] Creating 10 surfaces
[7660:7660:0413/003157.589301:VERBOSE4:vaapi_wrapper.cc(801)] plane 0: pitch: 1280 offset: 0
[7660:7660:0413/003157.589323:VERBOSE4:vaapi_wrapper.cc(801)] plane 1: pitch: 1280 offset: 921600
[7660:7660:0413/003157.589458:VERBOSE4:vaapi_wrapper.cc(801)] plane 0: pitch: 1280 offset: 0
[7660:7660:0413/003157.589480:VERBOSE4:vaapi_wrapper.cc(801)] plane 1: pitch: 1280 offset: 921600
[7660:7660:0413/003157.589567:VERBOSE4:vaapi_wrapper.cc(801)] plane 0: pitch: 1280 offset: 0
[7660:7660:0413/003157.589586:VERBOSE4:vaapi_wrapper.cc(801)] plane 1: pitch: 1280 offset: 921600
[7660:7660:0413/003157.589669:VERBOSE4:vaapi_wrapper.cc(801)] plane 0: pitch: 1280 offset: 0
[7660:7660:0413/003157.589689:VERBOSE4:vaapi_wrapper.cc(801)] plane 1: pitch: 1280 offset: 921600
[7660:7660:0413/003157.589772:VERBOSE4:vaapi_wrapper.cc(801)] plane 0: pitch: 1280 offset: 0
[7660:7660:0413/003157.589796:VERBOSE4:vaapi_wrapper.cc(801)] plane 1: pitch: 1280 offset: 921600
[7660:7660:0413/003157.589895:VERBOSE4:vaapi_wrapper.cc(801)] plane 0: pitch: 1280 offset: 0
[7660:7660:0413/003157.589917:VERBOSE4:vaapi_wrapper.cc(801)] plane 1: pitch: 1280 offset: 921600
[7660:7660:0413/003157.590011:VERBOSE4:vaapi_wrapper.cc(801)] plane 0: pitch: 1280 offset: 0
[7660:7660:0413/003157.590030:VERBOSE4:vaapi_wrapper.cc(801)] plane 1: pitch: 1280 offset: 921600
[7660:7660:0413/003157.590117:VERBOSE4:vaapi_wrapper.cc(801)] plane 0: pitch: 1280 offset: 0
[7660:7660:0413/003157.590136:VERBOSE4:vaapi_wrapper.cc(801)] plane 1: pitch: 1280 offset: 921600
[7660:7660:0413/003157.590222:VERBOSE4:vaapi_wrapper.cc(801)] plane 0: pitch: 1280 offset: 0
[7660:7660:0413/003157.590242:VERBOSE4:vaapi_wrapper.cc(801)] plane 1: pitch: 1280 offset: 921600
[7660:7660:0413/003157.590320:VERBOSE4:vaapi_wrapper.cc(801)] plane 0: pitch: 1280 offset: 0
[7660:7660:0413/003157.590340:VERBOSE4:vaapi_wrapper.cc(801)] plane 1: pitch: 1280 offset: 921600
[7660:8963:0413/003157.590410:VERBOSE4:vp8_decoder.cc(72)] id:0 keyframe:1 size:1280x720 show:1
[7660:8963:0413/003157.590447:VERBOSE4:vaapi_video_decode_accelerator.cc(835)] CreateVASurface(): VASurfaceID: 67108864
[7660:8963:0413/003157.590516:VERBOSE4:vaapi_wrapper.cc(1348)] Pending VA bufs to commit: 3
[7660:8963:0413/003157.590541:VERBOSE4:vaapi_wrapper.cc(1349)] Pending slice bufs to commit: 2
[7660:8963:0413/003157.600434:VERBOSE4:vaapi_wrapper.cc(1375)] Target VA surface 67108864
[7660:8963:0413/003157.600537:VERBOSE4:vaapi_video_decode_accelerator.cc(92)] ~InputBuffer(): id = 0
[7660:7660:0413/003157.600623:VERBOSE4:vaapi_video_decode_accelerator.cc(218)] OutputPicture(): Outputting VASurface 67108864 into pixmap bound to picture buffer id 0
[7660:7660:0413/003157.601673:VERBOSE4:vaapi_video_decode_accelerator.cc(230)] OutputPicture(): Notifying output picture id 0 for input 0 is ready. visible rect: 0,0 1280x720
[1:16:0413/003157.601986:VERBOSE3:rtc_video_decoder.cc(378)] PictureReady
[1:16:0413/003157.602197:VERBOSE3:rtc_video_decoder.cc(485)] NotifyEndOfBitstreamBuffer. id=0
[1:25:0413/003157.705060:VERBOSE3:rtc_video_decoder.cc(165)] Decode
[7660:7660:0413/003157.705512:VERBOSE4:vaapi_video_decode_accelerator.cc(445)] Decode(): Queueing new input buffer id: 1 size: 8209
[7660:7660:0413/003157.705599:VERBOSE4:vaapi_video_decode_accelerator.cc(260)] QueueInputBuffer(): Queueing new input buffer id: 1 size: 8209
[7660:8963:0413/003157.705726:VERBOSE4:vaapi_video_decode_accelerator.cc(337)] DecodeTask(): New |curr_input_buffer|, id 1 size: 8209B
[7660:8963:0413/003157.705759:VERBOSE4:vp8_decoder.cc(34)] New input stream id: 1 at: 0x7a4ed9b4b000 size: 8209
[7660:8963:0413/003157.705802:VERBOSE4:vp8_parser.cc(868)] Control part size: 4229
[7660:8963:0413/003157.705821:VERBOSE4:vp8_parser.cc(870)] DCT part 0 size: 3970
[7660:8963:0413/003157.705841:VERBOSE4:vp8_parser.cc(77)] Frame parsed, start: 0x7a4ed9b4b000, size: 8209, offsets: to first_part=10, to macroblock data (in bits)=514
[7660:8963:0413/003157.705859:VERBOSE4:vp8_decoder.cc(72)] id:1 keyframe:1 size:1280x720 show:1
[7660:8963:0413/003157.705881:VERBOSE4:vaapi_video_decode_accelerator.cc(835)] CreateVASurface(): VASurfaceID: 67108865
[7660:8963:0413/003157.705953:VERBOSE4:vaapi_wrapper.cc(1348)] Pending VA bufs to commit: 3
[7660:8963:0413/003157.705975:VERBOSE4:vaapi_wrapper.cc(1349)] Pending slice bufs to commit: 2
[7660:8963:0413/003157.706768:VERBOSE4:vaapi_wrapper.cc(1375)] Target VA surface 67108865
[7660:8963:0413/003157.706822:VERBOSE4:vaapi_video_decode_accelerator.cc(92)] ~InputBuffer(): id = 1
[7660:7660:0413/003157.706847:VERBOSE4:vaapi_video_decode_accelerator.cc(218)] OutputPicture(): Outputting VASurface 67108865 into pixmap bound to picture buffer id 1
[7660:7660:0413/003157.707530:VERBOSE4:vaapi_video_decode_accelerator.cc(230)] OutputPicture(): Notifying output picture id 1 for input 1 is ready. visible rect: 0,0 1280x720
[7660:7660:0413/003157.707612:VERBOSE4:vaapi_video_decode_accelerator.cc(472)] RecycleVASurfaceID(): VASurfaceID: 67108864
[1:16:0413/003157.707821:VERBOSE3:rtc_video_decoder.cc(378)] PictureReady
[1:16:0413/003157.708001:VERBOSE3:rtc_video_decoder.cc(485)] NotifyEndOfBitstreamBuffer. id=1
[1:16:0413/003157.722076:VERBOSE3:rtc_video_decoder.cc(714)] ReusePictureBuffer. id=0
[7660:7660:0413/003157.722607:VERBOSE4:vaapi_video_decode_accelerator.cc(585)] ReusePictureBuffer(): picture id=0
[1:25:0413/003157.742070:VERBOSE3:rtc_video_decoder.cc(165)] Decode
```

* vp8 decoding
```
[1:25:0413/003157.742070:VERBOSE3:rtc_video_decoder.cc(165)] Decode
[7660:7660:0413/003157.742785:VERBOSE4:vaapi_video_decode_accelerator.cc(445)] Decode(): Queueing new input buffer id: 2 size: 2111
[7660:7660:0413/003157.742833:VERBOSE4:vaapi_video_decode_accelerator.cc(260)] QueueInputBuffer(): Queueing new input buffer id: 2 size: 2111
[7660:8963:0413/003157.742902:VERBOSE4:vaapi_video_decode_accelerator.cc(337)] DecodeTask(): New |curr_input_buffer|, id 2 size: 2111B
[7660:8963:0413/003157.742945:VERBOSE4:vp8_decoder.cc(34)] New input stream id: 2 at: 0x7a4ed9b4c000 size: 2111
[7660:8963:0413/003157.743024:VERBOSE4:vp8_parser.cc(868)] Control part size: 1305
[7660:8963:0413/003157.743049:VERBOSE4:vp8_parser.cc(870)] DCT part 0 size: 803
[7660:8963:0413/003157.743091:VERBOSE4:vp8_parser.cc(77)] Frame parsed, start: 0x7a4ed9b4c000, size: 2111, offsets: to first_part=3, to macroblock data (in bits)=450
[7660:8963:0413/003157.743111:VERBOSE4:vp8_decoder.cc(72)] id:2 keyframe:0 size:0x0 show:1
[7660:8963:0413/003157.743134:VERBOSE4:vaapi_video_decode_accelerator.cc(835)] CreateVASurface(): VASurfaceID: 67108866
[7660:8963:0413/003157.743201:VERBOSE4:vaapi_wrapper.cc(1348)] Pending VA bufs to commit: 3
[7660:8963:0413/003157.743230:VERBOSE4:vaapi_wrapper.cc(1349)] Pending slice bufs to commit: 2
[7660:8963:0413/003157.743803:VERBOSE4:vaapi_wrapper.cc(1375)] Target VA surface 67108866
[7660:8963:0413/003157.743850:VERBOSE4:vaapi_video_decode_accelerator.cc(92)] ~InputBuffer(): id = 2
[7660:7660:0413/003157.743930:VERBOSE4:vaapi_video_decode_accelerator.cc(218)] OutputPicture(): Outputting VASurface 67108866 into pixmap bound to picture buffer id 2
[7660:7660:0413/003157.745025:VERBOSE4:vaapi_video_decode_accelerator.cc(230)] OutputPicture(): Notifying output picture id 2 for input 2 is ready. visible rect: 0,0 1280x720
[1:16:0413/003157.745327:VERBOSE3:rtc_video_decoder.cc(378)] PictureReady
[1:16:0413/003157.745514:VERBOSE3:rtc_video_decoder.cc(485)] NotifyEndOfBitstreamBuffer. id=2
[1:16:0413/003157.773588:VERBOSE3:rtc_video_decoder.cc(714)] ReusePictureBuffer. id=1
[7660:7660:0413/003157.774206:VERBOSE4:vaapi_video_decode_accelerator.cc(585)] ReusePictureBuffer(): picture id=1
[1:25:0413/003157.785867:VERBOSE3:rtc_video_decoder.cc(165)] Decode
[7660:7660:0413/003157.786770:VERBOSE4:vaapi_video_decode_accelerator.cc(445)] Decode(): Queueing new input buffer id: 3 size: 1942
[7660:7660:0413/003157.786859:VERBOSE4:vaapi_video_decode_accelerator.cc(260)] QueueInputBuffer(): Queueing new input buffer id: 3 size: 1942
[7660:8963:0413/003157.787631:VERBOSE4:vaapi_video_decode_accelerator.cc(337)] DecodeTask(): New |curr_input_buffer|, id 3 size: 1942B
[7660:8963:0413/003157.787673:VERBOSE4:vp8_decoder.cc(34)] New input stream id: 3 at: 0x7a4ed9b4b000 size: 1942
[7660:8963:0413/003157.787728:VERBOSE4:vp8_parser.cc(868)] Control part size: 1114
[7660:8963:0413/003157.787749:VERBOSE4:vp8_parser.cc(870)] DCT part 0 size: 825
[7660:8963:0413/003157.787780:VERBOSE4:vp8_parser.cc(77)] Frame parsed, start: 0x7a4ed9b4b000, size: 1942, offsets: to first_part=3, to macroblock data (in bits)=281
[7660:8963:0413/003157.787799:VERBOSE4:vp8_decoder.cc(72)] id:3 keyframe:0 size:0x0 show:1
[7660:8963:0413/003157.787827:VERBOSE4:vaapi_video_decode_accelerator.cc(835)] CreateVASurface(): VASurfaceID: 67108867
[7660:8963:0413/003157.787899:VERBOSE4:vaapi_wrapper.cc(1348)] Pending VA bufs to commit: 3
[7660:8963:0413/003157.787928:VERBOSE4:vaapi_wrapper.cc(1349)] Pending slice bufs to commit: 2
[7660:8963:0413/003157.788498:VERBOSE4:vaapi_wrapper.cc(1375)] Target VA surface 67108867
[7660:8963:0413/003157.788547:VERBOSE4:vaapi_video_decode_accelerator.cc(92)] ~InputBuffer(): id = 3
[7660:7660:0413/003157.788630:VERBOSE4:vaapi_video_decode_accelerator.cc(218)] OutputPicture(): Outputting VASurface 67108867 into pixmap bound to picture buffer id 3
[7660:7660:0413/003157.789212:VERBOSE4:vaapi_video_decode_accelerator.cc(230)] OutputPicture(): Notifying output picture id 3 for input 3 is ready. visible rect: 0,0 1280x720
[7660:7660:0413/003157.789313:VERBOSE4:vaapi_video_decode_accelerator.cc(472)] RecycleVASurfaceID(): VASurfaceID: 67108866
[1:16:0413/003157.789549:VERBOSE3:rtc_video_decoder.cc(378)] PictureReady
[1:16:0413/003157.789761:VERBOSE3:rtc_video_decoder.cc(485)] NotifyEndOfBitstreamBuffer. id=3
[1:16:0413/003157.817814:VERBOSE3:rtc_video_decoder.cc(714)] ReusePictureBuffer. id=2
[7660:7660:0413/003157.818294:VERBOSE4:vaapi_video_decode_accelerator.cc(585)] ReusePictureBuffer(): picture id=2
[1:25:0413/003157.837276:VERBOSE3:rtc_video_decoder.cc(165)] Decode
[7660:7660:0413/003157.839730:VERBOSE4:vaapi_video_decode_accelerator.cc(445)] Decode(): Queueing new input buffer id: 4 size: 3082
[7660:7660:0413/003157.839774:VERBOSE4:vaapi_video_decode_accelerator.cc(260)] QueueInputBuffer(): Queueing new input buffer id: 4 size: 3082
[7660:8963:0413/003157.839828:VERBOSE4:vaapi_video_decode_accelerator.cc(337)] DecodeTask(): New |curr_input_buffer|, id 4 size: 3082B
[7660:8963:0413/003157.839863:VERBOSE4:vp8_decoder.cc(34)] New input stream id: 4 at: 0x7a4ed9b3e000 size: 3082
[7660:8963:0413/003157.839919:VERBOSE4:vp8_parser.cc(868)] Control part size: 1270
[7660:8963:0413/003157.839940:VERBOSE4:vp8_parser.cc(870)] DCT part 0 size: 1809
[7660:8963:0413/003157.839967:VERBOSE4:vp8_parser.cc(77)] Frame parsed, start: 0x7a4ed9b3e000, size: 3082, offsets: to first_part=3, to macroblock data (in bits)=478
[7660:8963:0413/003157.839987:VERBOSE4:vp8_decoder.cc(72)] id:4 keyframe:0 size:0x0 show:1
[7660:8963:0413/003157.840010:VERBOSE4:vaapi_video_decode_accelerator.cc(835)] CreateVASurface(): VASurfaceID: 67108868
[7660:8963:0413/003157.840047:VERBOSE4:vaapi_wrapper.cc(1348)] Pending VA bufs to commit: 3
[7660:8963:0413/003157.840063:VERBOSE4:vaapi_wrapper.cc(1349)] Pending slice bufs to commit: 2
[7660:8963:0413/003157.840730:VERBOSE4:vaapi_wrapper.cc(1375)] Target VA surface 67108868
[7660:8963:0413/003157.840852:VERBOSE4:vaapi_video_decode_accelerator.cc(92)] ~InputBuffer(): id = 4
[7660:7660:0413/003157.841415:VERBOSE4:vaapi_video_decode_accelerator.cc(218)] OutputPicture(): Outputting VASurface 67108868 into pixmap bound to picture buffer id 4
[7660:7660:0413/003157.842072:VERBOSE4:vaapi_video_decode_accelerator.cc(230)] OutputPicture(): Notifying output picture id 4 for input 4 is ready. visible rect: 0,0 1280x720
[1:16:0413/003157.842403:VERBOSE3:rtc_video_decoder.cc(378)] PictureReady
[7660:7660:0413/003157.842448:VERBOSE4:vaapi_video_decode_accelerator.cc(472)] RecycleVASurfaceID(): VASurfaceID: 67108867
[1:16:0413/003157.843374:VERBOSE3:rtc_video_decoder.cc(485)] NotifyEndOfBitstreamBuffer. id=4
[1:16:0413/003157.851397:VERBOSE3:rtc_video_decoder.cc(714)] ReusePictureBuffer. id=3
[7660:7660:0413/003157.852293:VERBOSE4:vaapi_video_decode_accelerator.cc(585)] ReusePictureBuffer(): picture id=3
[1:25:0413/003157.922758:VERBOSE3:rtc_video_decoder.cc(165)] Decode
```

* vp9 decoding
```
[1:54:0412/183539.823341:VERBOSE3:rtc_video_decoder.cc(165)] Decode
[15166:15166:0412/183539.823728:VERBOSE4:vaapi_video_decode_accelerator.cc(445)] Decode(): Queueing new input buffer id: 221 size: 11712
[15166:15166:0412/183539.823777:VERBOSE4:vaapi_video_decode_accelerator.cc(260)] QueueInputBuffer(): Queueing new input buffer id: 221 size: 11712
[15166:16643:0412/183539.823866:VERBOSE4:vaapi_video_decode_accelerator.cc(337)] DecodeTask(): New |curr_input_buffer|, id 221 size: 11712B
[15166:16643:0412/183539.823905:VERBOSE4:vp9_decoder.cc(33)] New input stream id: 221 at: 0x7a98a12a3000 size: 11712
[15166:16643:0412/183539.823933:VERBOSE2:vp9_parser.cc(442)] ParseNextFrame
[15166:16643:0412/183539.823957:VERBOSE2:vp9_uncompressed_header_parser.cc(916)] Vp9UncompressedHeaderParser::Parse
[15166:16643:0412/183539.823985:VERBOSE4:vaapi_video_decode_accelerator.cc(835)] CreateVASurface(): VASurfaceID: 67108866
[15166:16643:0412/183539.824009:VERBOSE2:vp9_decoder.cc(153)] Render resolution: 0,0 1280x720
[15166:16643:0412/183539.824053:VERBOSE4:vaapi_wrapper.cc(1348)] Pending VA bufs to commit: 1
[15166:16643:0412/183539.824072:VERBOSE4:vaapi_wrapper.cc(1349)] Pending slice bufs to commit: 2
[15166:16643:0412/183539.824682:VERBOSE4:vaapi_wrapper.cc(1375)] Target VA surface 67108866
[15166:16643:0412/183539.824754:VERBOSE2:vp9_parser.cc(442)] ParseNextFrame
[15166:16643:0412/183539.824780:VERBOSE4:vaapi_video_decode_accelerator.cc(92)] ~InputBuffer(): id = 221
[15166:15166:0412/183539.824867:VERBOSE4:vaapi_video_decode_accelerator.cc(218)] OutputPicture(): Outputting VASurface 67108866 into pixmap bound to picture buffer id 12
[15166:15166:0412/183539.825142:VERBOSE4:vaapi_video_decode_accelerator.cc(230)] OutputPicture(): Notifying output picture id 12 for input 221 is ready. visible rect: 0,0 1280x720
[15166:15166:0412/183539.825414:VERBOSE4:vaapi_video_decode_accelerator.cc(472)] RecycleVASurfaceID(): VASurfaceID: 67108873
[15166:16643:0412/183539.825622:VERBOSE2:vp9_parser.cc(442)] ParseNextFrame
[1:16:0412/183539.826154:VERBOSE3:rtc_video_decoder.cc(377)] PictureReady
[1:16:0412/183539.826325:VERBOSE3:rtc_video_decoder.cc(484)] NotifyEndOfBitstreamBuffer. id=221
[1:16:0412/183539.837155:VERBOSE3:rtc_video_decoder.cc(713)] ReusePictureBuffer. id=11
[15166:15166:0412/183539.838261:VERBOSE4:vaapi_video_decode_accelerator.cc(585)] ReusePictureBuffer(): picture id=11
[1:54:0412/183539.884554:VERBOSE3:rtc_video_decoder.cc(165)] Decode
[15166:15166:0412/183539.884979:VERBOSE4:vaapi_video_decode_accelerator.cc(445)] Decode(): Queueing new input buffer id: 222 size: 8273
[15166:15166:0412/183539.885035:VERBOSE4:vaapi_video_decode_accelerator.cc(260)] QueueInputBuffer(): Queueing new input buffer id: 222 size: 8273
[15166:16643:0412/183539.885146:VERBOSE4:vaapi_video_decode_accelerator.cc(337)] DecodeTask(): New |curr_input_buffer|, id 222 size: 8273B
[15166:16643:0412/183539.885183:VERBOSE4:vp9_decoder.cc(33)] New input stream id: 222 at: 0x7a98a12a3000 size: 8273
[15166:16643:0412/183539.885207:VERBOSE2:vp9_parser.cc(442)] ParseNextFrame
[15166:16643:0412/183539.885231:VERBOSE2:vp9_uncompressed_header_parser.cc(916)] Vp9UncompressedHeaderParser::Parse
[15166:16643:0412/183539.885260:VERBOSE4:vaapi_video_decode_accelerator.cc(835)] CreateVASurface(): VASurfaceID: 67108867
[15166:16643:0412/183539.885288:VERBOSE2:vp9_decoder.cc(153)] Render resolution: 0,0 1280x720
[15166:16643:0412/183539.885356:VERBOSE4:vaapi_wrapper.cc(1348)] Pending VA bufs to commit: 1
[15166:16643:0412/183539.885387:VERBOSE4:vaapi_wrapper.cc(1349)] Pending slice bufs to commit: 2
[15166:16643:0412/183539.886140:VERBOSE4:vaapi_wrapper.cc(1375)] Target VA surface 67108867
[15166:16643:0412/183539.886221:VERBOSE2:vp9_parser.cc(442)] ParseNextFrame
[15166:16643:0412/183539.886250:VERBOSE4:vaapi_video_decode_accelerator.cc(92)] ~InputBuffer(): id = 222
[15166:15166:0412/183539.886252:VERBOSE4:vaapi_video_decode_accelerator.cc(218)] OutputPicture(): Outputting VASurface 67108867 into pixmap bound to picture buffer id 10
[15166:15166:0412/183539.886470:VERBOSE4:vaapi_video_decode_accelerator.cc(230)] OutputPicture(): Notifying output picture id 10 for input 222 is ready. visible rect: 0,0 1280x720
[15166:15166:0412/183539.886547:VERBOSE4:vaapi_video_decode_accelerator.cc(472)] RecycleVASurfaceID(): VASurfaceID: 67108866
[1:16:0412/183539.886691:VERBOSE3:rtc_video_decoder.cc(377)] PictureReady
[1:16:0412/183539.886963:VERBOSE3:rtc_video_decoder.cc(484)] NotifyEndOfBitstreamBuffer. id=222
[15166:16643:0412/183539.887847:VERBOSE2:vp9_parser.cc(442)] ParseNextFrame
[1:16:0412/183539.896239:VERBOSE3:rtc_video_decoder.cc(713)] ReusePictureBuffer. id=12
[15166:15166:0412/183539.897589:VERBOSE4:vaapi_video_decode_accelerator.cc(585)] ReusePictureBuffer(): picture id=12
[1:54:0412/183539.945502:VERBOSE3:rtc_video_decoder.cc(165)] Decode
```

* destroy due to decode error
```
[1413:3718:0411/202849.684212:VERBOSE1:vaapi_video_decode_accelerator.cc(385)] DecodeTask(): Error decoding stream
[1413:1413:0411/202849.684281:VERBOSE1:vaapi_video_decode_accelerator.cc(123)] NotifyError(): Notifying of error 4
[1413:1413:0411/202849.684358:VERBOSE2:vaapi_video_decode_accelerator.cc(758)] Cleanup(): Destroying VAVDA
[1:16:0411/202849.685053:ERROR:rtc_video_decoder.cc(529)] VDA Error:4
[1:16:0411/202849.685405:VERBOSE2:rtc_video_decoder.cc(786)] DestroyVDA
[1413:1413:0411/202849.686723:VERBOSE2:vaapi_wrapper.cc(772)] Destroying 10 surfaces
[1413:1413:0411/202849.686846:VERBOSE4:vaapi_video_decode_accelerator.cc(92)] ~InputBuffer(): id = 2
[1:32:0411/202849.775675:VERBOSE3:rtc_video_decoder.cc(165)] Decode
[1:32:0411/202849.776177:ERROR:rtc_video_decoder.cc(175)] Decoding error occurred.
[1:32:0411/202849.776304:VERBOSE2:rtc_video_decoder.cc(284)] Release
[1:32:0411/202849.776564:VERBOSE2:rtc_video_decoder.cc(665)] Reset_Locked
[1:16:0411/202849.776778:VERBOSE2:rtc_video_decoder.cc(677)] ResetInternal
[1:32:0411/202849.776732:WARNING:generic_decoder.cc(239)] Failed to decode frame with timestamp 772864909, error code: -1
```

# Camera
* Need to be optimized
```
in renderer process
capture thread: VideoCaptureImpl::OnBufferReady() delivers shm memory
pool thread: GpuMemoryBufferVideoFramePool::PoolImpl::BindAndCreateMailboxesHardwareFrameResources() uploads it to texture
cc thread: VideoResourceUpdater::CreateExternalResourcesFromVideoFrame() render the texture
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