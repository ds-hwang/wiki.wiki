# Class diagram
![](https://lh5.googleusercontent.com/AvKsmAQ2zo1X-40GA1d8e9Nb5o5Qn5IGGcytXaDPuYWgS-RY_V9SOzNdbFnZ0jnywb99m821436KnMXo5Z5G8xTMiHMgvebU1qwt7cHa3upPERKUj7ogrqX8)

![StreamTexture creation](https://raw.github.com/ds-hwang/wiki/master/Video-acceleration/HTMLVideoArchAndroid_New.png)
* [StreamTexture does not display in ubercomp](https://code.google.com/p/chromium/issues/detail?id=282700)

## GPU decoder class diagram
* [key CL](https://chromium-review.googlesource.com/c/chromium/src/+/947545)
```
For VaapiVDA, the relationship is:

{H264,VP8,VP9}Picture
         ^    |
         |     -[owns] -> H264/VP8/VP9 specific metadata
      [is a]
         |
Vaapi{H624,VP8,VP9}Picture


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

# Enable Intel hw video acceleration
* `> sudo apt-get install libva*`
* `export GYP_DEFINES='proprietary_codecs=1 ffmpeg_branding=Chrome'`
* apply [this CL](https://codereview.chromium.org/1743543004/)

# Reference
* [Video & compositor](http://www.chromium.org/developers/design-documents/video-playback-and-compositor)
* [Media](http://www.chromium.org/audio-video)
* [Video](http://www.chromium.org/developers/design-documents/video)
* [LinuxHWVideoDecode](https://code.google.com/p/chromium/wiki/LinuxHWVideoDecode)