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
```
content::GpuVideoDecodeAcceleratorHost::GpuVideoDecodeAcceleratorHost()
content::CommandBufferProxyImpl::CreateVideoDecoder() // Send GpuCommandBufferMsg_CreateVideoDecoder to gpu process
content::GpuChannelHost::CreateVideoDecoder()
content::RendererGpuVideoAcceleratorFactories::CreateVideoDecodeAccelerator()
media::GpuVideoDecoder::Initialize() // own vda_ as GpuVideoDecodeAcceleratorHost
media::DecoderSelector<>::DoInitializeDecoder()
media::DecoderSelector<>::InitializeDecoder()
media::DecoderSelector<>::SelectDecoder()
media::VideoFrameStream::Initialize()
media::VideoRendererImpl::Initialize()
media::Pipeline::InitializeVideoRenderer()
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
commit 2624e07b1af7e29f6e78be29475975f9567ff1c8
Author: Dongseong Hwang <dongseong.hwang@intel.com>
Date:   Mon Feb 24 16:50:53 2014 +0200

    Enable Video acceleration

diff --git a/content/common/gpu/media/gpu_video_decode_accelerator.cc b/content/common/gpu/media/gpu_video_decode_accelerator.cc
index 9ec8139..02bb92d 100644
--- a/content/common/gpu/media/gpu_video_decode_accelerator.cc
+++ b/content/common/gpu/media/gpu_video_decode_accelerator.cc
@@ -28,7 +28,7 @@
 #elif defined(OS_CHROMEOS) && defined(ARCH_CPU_ARMEL) && defined(USE_X11)
 #include "content/common/gpu/media/v4l2_video_decode_accelerator.h"
 #include "content/common/gpu/media/v4l2_video_device.h"
-#elif defined(OS_CHROMEOS) && defined(ARCH_CPU_X86_FAMILY) && defined(USE_X11)
+#elif defined(ARCH_CPU_X86_FAMILY) && defined(USE_X11)
 #include "content/common/gpu/media/vaapi_video_decode_accelerator.h"
 #include "ui/gl/gl_context_glx.h"
 #include "ui/gl/gl_implementation.h"
@@ -284,7 +284,7 @@ void GpuVideoDecodeAccelerator::Initialize(
                                      make_context_current_,
                                      device.Pass(),
                                      io_message_loop_));
-#elif defined(OS_CHROMEOS) && defined(ARCH_CPU_X86_FAMILY) && defined(USE_X11)
+#elif defined(ARCH_CPU_X86_FAMILY) && defined(USE_X11)
   if (gfx::GetGLImplementation() != gfx::kGLImplementationDesktopGL) {
     VLOG(1) << "HW video decode acceleration not available without "
                "DesktopGL (GLX).";
diff --git a/content/common/sandbox_linux/bpf_gpu_policy_linux.cc b/content/common/sandbox_linux/bpf_gpu_policy_linux.cc
index 2460f02..e99f583 100644
--- a/content/common/sandbox_linux/bpf_gpu_policy_linux.cc
+++ b/content/common/sandbox_linux/bpf_gpu_policy_linux.cc
@@ -75,7 +75,7 @@ inline bool IsArchitectureArm() {
 bool IsAcceleratedVideoDecodeEnabled() {
   // Accelerated video decode is currently enabled on Chrome OS,
   // but not on Linux: crbug.com/137247.
-  bool is_enabled = IsChromeOS();
+  bool is_enabled = true;
 
   const CommandLine& command_line = *CommandLine::ForCurrentProcess();
   is_enabled &=
@@ -222,6 +222,7 @@ bool GpuProcessPolicy::PreSandboxHook() {
       } else if (IsArchitectureI386()) {
         I965DrvVideoPath = "/usr/lib/va/drivers/i965_drv_video.so";
       }
+      I965DrvVideoPath = "/usr/lib/x86_64-linux-gnu/dri/i965_drv_video.so";
 
       dlopen(I965DrvVideoPath, RTLD_NOW|RTLD_GLOBAL|RTLD_NODELETE);
       dlopen("libva.so.1", RTLD_NOW|RTLD_GLOBAL|RTLD_NODELETE);
diff --git a/content/content_common.gypi b/content/content_common.gypi
index ec4cd69..fd7aa63 100644
--- a/content/content_common.gypi
+++ b/content/content_common.gypi
@@ -561,7 +561,7 @@
         ],
       },
     }],
-    ['target_arch != "arm" and chromeos == 1 and use_x11 == 1', {
+    ['target_arch != "arm" and use_x11 == 1', {
       'sources': [
         'common/gpu/media/h264_dpb.cc',
         'common/gpu/media/h264_dpb.h',
diff --git a/content/content_tests.gypi b/content/content_tests.gypi
index 2316a4e..3d4750f 100644
--- a/content/content_tests.gypi
+++ b/content/content_tests.gypi
@@ -1333,7 +1333,7 @@
           },
         ]
     }],
-    ['chromeos==1 and use_x11 == 1 and target_arch != "arm"', {
+    ['use_x11 == 1 and target_arch != "arm"', {
       'targets': [
           {
             'target_name': 'vaapi_h264_decoder_unittest',
diff --git a/media/filters/gpu_video_decoder.cc b/media/filters/gpu_video_decoder.cc
index 364640a..930910e 100644
--- a/media/filters/gpu_video_decoder.cc
+++ b/media/filters/gpu_video_decoder.cc
@@ -154,7 +154,7 @@ void GpuVideoDecoder::Initialize(const VideoDecoderConfig& config,
                  BindToCurrentLoop(orig_status_cb));
 
   bool previously_initialized = config_.IsValidConfig();
-#if !defined(OS_CHROMEOS) && !defined(OS_WIN)
+#if !defined(OS_CHROMEOS) && !defined(OS_WIN) && !(defined(OS_LINUX) && defined(ARCH_CPU_X86_FAMILY))
   if (previously_initialized) {
     // TODO(xhwang): Make GpuVideoDecoder reinitializable.
     // See http://crbug.com/233608
diff --git a/media/media.gyp b/media/media.gyp
index fcd4827..c4745c2 100644
--- a/media/media.gyp
+++ b/media/media.gyp
@@ -597,7 +597,7 @@
           ],
         }],
         # A simple WebM encoder for animated avatars on ChromeOS.
-        ['chromeos==1', {
+        ['chromeos==1 or OS=="linux"', {
           'dependencies': [
             '../third_party/libvpx/libvpx.gyp:libvpx',
             '../third_party/libyuv/libyuv.gyp:libyuv',
```

# Reference
* [Video & compositor](http://www.chromium.org/developers/design-documents/video-playback-and-compositor)
* [Media](http://www.chromium.org/audio-video)
* [Video](http://www.chromium.org/developers/design-documents/video)
* [LinuxHWVideoDecode](https://code.google.com/p/chromium/wiki/LinuxHWVideoDecode)