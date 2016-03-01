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
* add following patch
```
From 3d1954868387f217446fb8f9b79c9792c541c952 Mon Sep 17 00:00:00 2001
From: Dongseong Hwang <dongseong.hwang@intel.com>
Date: Thu, 2 Oct 2014 18:32:53 +0300
Subject: [PATCH] Enable Accelerated Video

---
 content/common/gpu/media/gpu_video_decode_accelerator.cc | 4 ++--
 content/common/sandbox_linux/bpf_gpu_policy_linux.cc     | 2 +-
 content/content_common.gypi                              | 2 +-
 content/content_tests.gypi                               | 4 ++--
 content/public/common/content_switches.cc                | 2 +-
 content/public/common/content_switches.h                 | 2 +-
 media/media.gyp                                          | 4 ++--
 7 files changed, 10 insertions(+), 10 deletions(-)

diff --git a/content/common/gpu/media/gpu_video_decode_accelerator.cc b/content/common/gpu/media/gpu_video_decode_accelerator.cc
index 025d971..c82443b 100644
--- a/content/common/gpu/media/gpu_video_decode_accelerator.cc
+++ b/content/common/gpu/media/gpu_video_decode_accelerator.cc
@@ -31,7 +31,7 @@
 #elif defined(OS_CHROMEOS) && defined(ARCH_CPU_ARMEL) && defined(USE_X11)
 #include "content/common/gpu/media/v4l2_video_decode_accelerator.h"
 #include "content/common/gpu/media/v4l2_video_device.h"
-#elif defined(OS_CHROMEOS) && defined(ARCH_CPU_X86_FAMILY) && defined(USE_X11)
+#elif defined(ARCH_CPU_X86_FAMILY) && defined(USE_X11)
 #include "content/common/gpu/media/vaapi_video_decode_accelerator.h"
 #include "ui/gl/gl_context_glx.h"
 #include "ui/gl/gl_implementation.h"
@@ -273,7 +273,7 @@ void GpuVideoDecodeAccelerator::Initialize(
       make_context_current_,
       device.Pass(),
       io_message_loop_));
-#elif defined(OS_CHROMEOS) && defined(ARCH_CPU_X86_FAMILY) && defined(USE_X11)
+#elif defined(ARCH_CPU_X86_FAMILY) && defined(USE_X11)
   if (gfx::GetGLImplementation() != gfx::kGLImplementationDesktopGL) {
     VLOG(1) << "HW video decode acceleration not available without "
                "DesktopGL (GLX).";
diff --git a/content/common/sandbox_linux/bpf_gpu_policy_linux.cc b/content/common/sandbox_linux/bpf_gpu_policy_linux.cc
index e52f433..57b25a0 100644
--- a/content/common/sandbox_linux/bpf_gpu_policy_linux.cc
+++ b/content/common/sandbox_linux/bpf_gpu_policy_linux.cc
@@ -228,7 +228,7 @@ bool GpuProcessPolicy::PreSandboxHook() {
       const char* I965DrvVideoPath = NULL;
 
       if (IsArchitectureX86_64()) {
-        I965DrvVideoPath = "/usr/lib64/va/drivers/i965_drv_video.so";
+        I965DrvVideoPath = "/usr/lib/x86_64-linux-gnu/dri/i965_drv_video.so";   // FIXME: over 80
       } else if (IsArchitectureI386()) {
         I965DrvVideoPath = "/usr/lib/va/drivers/i965_drv_video.so";
       }
diff --git a/content/content_common.gypi b/content/content_common.gypi
index b715ea9..6a88dbd 100644
--- a/content/content_common.gypi
+++ b/content/content_common.gypi
@@ -765,7 +765,7 @@
         '<(DEPTH)/third_party/khronos',
       ],
     }],
-    ['target_arch != "arm" and chromeos == 1 and use_x11 == 1', {
+    ['target_arch != "arm" and use_x11 == 1', {
       'dependencies': [
         '../media/media.gyp:media',
         '../third_party/libyuv/libyuv.gyp:libyuv',
diff --git a/content/content_tests.gypi b/content/content_tests.gypi
index bd85b66..5e28f19 100644
--- a/content/content_tests.gypi
+++ b/content/content_tests.gypi
@@ -1528,7 +1528,7 @@
           },
         ]
     }],
-    ['chromeos==1 and use_x11 == 1 and target_arch != "arm"', {
+    ['use_x11 == 1 and target_arch != "arm"', {
       'targets': [
           {
             'target_name': 'vaapi_h264_decoder_unittest',
@@ -1551,7 +1551,7 @@
           },
         ]
     }],
-    ['chromeos==1 and (target_arch == "arm" or use_x11 == 1)', {
+    ['(chromeos==1 and target_arch == "arm") or use_x11 == 1', {
       'targets': [
         {
           'target_name': 'video_encode_accelerator_unittest',
diff --git a/content/public/common/content_switches.cc b/content/public/common/content_switches.cc
index fca420a..b5e74a9 100644
--- a/content/public/common/content_switches.cc
+++ b/content/public/common/content_switches.cc
@@ -912,11 +912,11 @@ const char kDisableWebAudio[]               = "disable-webaudio";
 #if defined(OS_CHROMEOS)
 // Disables panel fitting (used for mirror mode).
 const char kDisablePanelFitting[]           = "disable-panel-fitting";
+#endif
 
 // Enables VA-API accelerated video encode.
 const char kDisableVaapiAcceleratedVideoEncode[] =
     "disable-vaapi-accelerated-video-encode";
-#endif
 
 #if defined(OS_LINUX) && !defined(OS_CHROMEOS)
 // Allows sending text-to-speech requests to speech-dispatcher, a common
diff --git a/content/public/common/content_switches.h b/content/public/common/content_switches.h
index 5cd48b5..995fd79 100644
--- a/content/public/common/content_switches.h
+++ b/content/public/common/content_switches.h
@@ -264,8 +264,8 @@ CONTENT_EXPORT extern const char kDisableWebAudio[];
 
 #if defined(OS_CHROMEOS)
 CONTENT_EXPORT extern const char kDisablePanelFitting[];
-CONTENT_EXPORT extern const char kDisableVaapiAcceleratedVideoEncode[];
 #endif
+CONTENT_EXPORT extern const char kDisableVaapiAcceleratedVideoEncode[];
 
 #if defined(OS_LINUX) && !defined(OS_CHROMEOS)
 CONTENT_EXPORT extern const char kEnableSpeechDispatcher[];
diff --git a/media/media.gyp b/media/media.gyp
index 0539cc4..28aa933 100644
--- a/media/media.gyp
+++ b/media/media.gyp
@@ -661,7 +661,7 @@
           ],
         }],
         # For VaapiVideoEncodeAccelerator.
-        ['target_arch != "arm" and chromeos == 1 and use_x11 == 1', {
+        ['target_arch != "arm" and use_x11 == 1', {
           'sources': [
             'filters/h264_bitstream_buffer.cc',
             'filters/h264_bitstream_buffer.h',
@@ -1365,7 +1365,7 @@
             }],
           ],
         }],
-        ['target_arch != "arm" and chromeos == 1 and use_x11 == 1', {
+        ['target_arch != "arm" and use_x11 == 1', {
           'sources': [
             'filters/h264_bitstream_buffer_unittest.cc',
           ],
-- 
1.9.1
```

# Reference
* [Video & compositor](http://www.chromium.org/developers/design-documents/video-playback-and-compositor)
* [Media](http://www.chromium.org/audio-video)
* [Video](http://www.chromium.org/developers/design-documents/video)
* [LinuxHWVideoDecode](https://code.google.com/p/chromium/wiki/LinuxHWVideoDecode)