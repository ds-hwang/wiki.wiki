It's follow-up of [[Ozone egltest & GBM]]

# Intro
## Relevant Flags
* --enable-hardware-overlays : if overlay is enable?
 * BrowserCompositorOverlayCandidateValidatorOzone is created if conditions are met.
 * CompositorOverlayCandidateValidatorOzone::GetStrategies() provides OverlayStrategySingleOnTop and OverlayStrategyUnderlay
* --enable-drm-atomic
* --ozone-use-surfaceless : Chromium did swapbuffer by itself via overlay plane switch instead of using eglSwapBuffer. Deprecated. Ozone always use it.
 * Browser process uses GpuSurfacelessBrowserCompositorOutputSurface instead of GpuBrowserCompositorOutputSurface.
* --enable-webgl-image-chromium : overlay webgl
* android flag
 * --force-video-overlays
 * --force-overlay-fullscreen-video : When video element become in fullscreen mode, WebMediaPlayerImpl makes it layer.
* software video overlay test
 * --disable-accelerated-video-decode
 * --enable-native-gpu-memory-buffers
 * --enable-gpu-memory-buffer-video-frames : overlay sw video

## Check
```
cat /sys/kernel/debug/dri/0/i915_display_info
cat /sys/kernel/debug/dri/0/i915_fbc_status
```

# Overlay
## How to test
```
./app_shell --no-sandbox --load-apps=/opt/google/chrome/remote/samples/overlay-video/ --enable-hardware-overlays --enable-drm-atomic
./chrome --ui-prioritize-in-gpu-process --use-gl=egl --user-data-dir=/home/chronos/ --bwsi --login-user='$guest' --login-profile=user --incognito --proxy-pac-url=http://autoproxy.intel.com --no-sandbox --enable-hardware-overlays --enable-drm-atomic http://browsertests.herokuapp.com/media/fullscreen.html
./chrome --ui-prioritize-in-gpu-process --use-gl=egl --user-data-dir=/home/chronos/ --bwsi --login-user='$guest' --login-profile=user --incognito --proxy-pac-url=http://autoproxy.intel.com --no-sandbox --enable-hardware-overlays --enable-drm-atomic http://www.quirksmode.org/html5/tests/video.html
```

# Flow
## Browser process
### Get overlay
* Browser compositor
```
#1 0x7f433521055a cc::OverlayCandidate::FromDrawQuad()
#2 0x7f4335208faa cc::OverlayStrategySingleOnTop::Attempt()
#3 0x7f433520885a cc::OverlayProcessor::ProcessForOverlays()
#4 0x7f4335206902 cc::DirectRenderer::DrawFrame()
#5 0x7f4335302a45 cc::Display::DrawAndSwap()
#6 0x7f4335304afe cc::DisplayScheduler::DrawAndSwap()
#7 0x7f4335304fff cc::DisplayScheduler::OnBeginFrameDeadline()
#8 0x7f43342260d0 base::debug::TaskAnnotator::RunTask()
#9 0x7f43341f1a99 base::MessageLoop::RunTask()
#10 0x7f43341f1e06 base::MessageLoop::DeferOrRunPendingTask()
#11 0x7f43341f2897 base::MessageLoop::DoWork()
#12 0x7f4334224449 base::MessagePumpLibevent::Run()
#13 0x7f43341fece4 base::RunLoop::Run()
#14 0x7f43341d8249 extensions::ShellBrowserMainParts::MainMessageLoopRun()
#15 0x7f433439fd4c content::BrowserMainLoop::RunMainMessageLoopParts()
#16 0x7f43343a1745 content::BrowserMainRunnerImpl::Run()
#17 0x7f4336b15229 content::BrowserMain()
#18 0x7f4336721e3b content::RunNamedProcessTypeMain()
#19 0x7f4336721f7a content::ContentMainRunnerImpl::Run()
#20 0x7f4336720509 content::ContentMain()
#21 0x7f43341ce5ef main
```

### schedule overlay
* overlay layer
```
#1 0x7f2292f84465 cc::GLRenderer::ScheduleOverlays()
#2 0x7f2292f93743 cc::GLRenderer::FinishDrawingFrame()
#3 0x7f2292fdce6a cc::DirectRenderer::DrawFrame()
#4 0x7f22930ceac5 cc::Display::DrawAndSwap()
#5 0x7f22930d0b7e cc::DisplayScheduler::DrawAndSwap()
...
#19 0x7f2291fd89cf main
```

* output surface
```
#1 0x7f2292366a4e content::GpuSurfacelessBrowserCompositorOutputSurface::SwapBuffers()
#2 0x7f2292f93a5f cc::GLRenderer::SwapBuffers()
#3 0x7f22930ceade cc::Display::DrawAndSwap()
#4 0x7f22930d0b7e cc::DisplayScheduler::DrawAndSwap()
...
#18 0x7f2291fd89cf main
```

## GPU process
### scalar and format conversion
* in DrmThread
```
#2 0x7f22a2216242 media::VaapiWrapper::ProcessPixmap()
#3 0x7f22a221c7b8 base::internal::Invoker<base::internal::BindState<bool (media::VaapiWrapper::*)()>::Run()
#4 0x7f22a284a5d5 ui::GbmPixmap::ProcessBuffer()
#5 0x7f22a284abcd base::internal::Invoker<base::internal::BindState<scoped_refptr<ui::ScanoutBuffer> (ui::GbmPixmap::*)()>::Run()
#6 0x7f22a283e6f6 ui::DrmOverlayValidator::PrepareBuffersForPageFlip()
#7 0x7f22a2848208 ui::DrmWindow::SchedulePageFlip()
#8 0x7f22a28402bd ui::DrmThread::SchedulePageFlip()
#9 0x7f22a85f9738 base::debug::TaskAnnotator::RunTask()
...
#19 0x7f22a08ba5cd clone
```

## schedule PageFlip
```
#1 0x7fe417310883 ui::HardwareDisplayPlaneManager::AssignOverlayPlanes()
#2 0x7fe4172f2d0b ui::CrtcController::SchedulePageFlip()
#3 0x7fe41730d6e7 ui::HardwareDisplayController::ActualSchedulePageFlip()
#4 0x7fe4173073ff ui::DrmWindow::SchedulePageFlip()
#5 0x7fe4172ff3ed ui::DrmThread::SchedulePageFlip()
#6 0x7fe41d0b8738 base::debug::TaskAnnotator::RunTask()
...
#16 0x7fe4153795cd clone

or

#2 0x7fdcac9b19d1 ui::HardwareDisplayPlaneManager::AssignOverlayPlanes()
#3 0x7fdcac993bdb ui::CrtcController::SchedulePageFlip()
#4 0x7fdcac9ae5b7 ui::HardwareDisplayController::ActualSchedulePageFlip()
#5 0x7fdcac9ae832 ui::HardwareDisplayController::TestPageFlip()
#6 0x7fdcac99dc0e ui::DrmOverlayValidator::TestPageFlip()
#7 0x7fdcac9a832c ui::DrmWindow::TestPageFlip()
#8 0x7fdcac9a05a2 ui::DrmThread::CheckOverlayCapabilities()
#9 0x7fdcb2759738 base::debug::TaskAnnotator::RunTask()
...
#19 0x7fdcaaa1a5cd clone
```

## actual PageFlip
```
#0 0x7f01e28a58f5 ui::DrmDevice::CommitProperties()
#1 0x7f9a2b12c8be ui::HardwareDisplayPlaneManagerAtomic::Commit()
#2 0x7f9a2b116755 ui::HardwareDisplayController::ActualSchedulePageFlip()
#3 0x7f9a2b1103ff ui::DrmWindow::SchedulePageFlip()
#4 0x7f9a2b1083ed ui::DrmThread::SchedulePageFlip()
#5 0x7f9a30ec1738 base::debug::TaskAnnotator::RunTask()
...
#15 0x7f9a291825cd clone

or

#1 0x7f01e28a58f5 ui::DrmDevice::CommitProperties()
#2 0x7f01e28a58f5 ui::HardwareDisplayPlaneManagerAtomic::Commit()
#3 0x7f01e288f625 ui::HardwareDisplayController::ActualSchedulePageFlip()
#4 0x7f01e288f832 ui::HardwareDisplayController::TestPageFlip()
#5 0x7f01e287ec0e ui::DrmOverlayValidator::TestPageFlip()
#6 0x7f01e288932c ui::DrmWindow::TestPageFlip()
#7 0x7f01e28815a2 ui::DrmThread::CheckOverlayCapabilities()
#8 0x7f01e863a738 base::debug::TaskAnnotator::RunTask()
...
#18 0x7f01e08fb5cd clone
```