It's follow-up of [[Ozone egltest & GBM]]

# Relevant Flags
* --enable-hardware-overlays : if overlay is enable?
 * it's not enough to enable overlay because it needs overlay candidates. see next flag
 * BrowserCompositorOverlayCandidateValidatorOzone is created if conditions are met.
* --ozone-test-single-overlay-support : it includes above flags. it provides test OverlayCandidatesOzone, which is SingleOverlay. see GbmSurfaceFactory::GetOverlayCandidates()
* --enable-overlay-fullscreen-video : When video element become in fullscreen mode, Blink makes it layer.
* --ozone-use-surfaceless : Chromium did swapbuffer by itself via overlay plane switch instead of using eglSwapBuffer.
 * Browser process uses GpuSurfacelessBrowserCompositorOutputSurface instead of GpuBrowserCompositorOutputSurface.
* --enable-webgl-image-chromium : overlay webgl
* --enable-gpu-memory-buffer-video-frames : overlay sw video

# Overlay
## How to test
```
./app_shell --ozone-platform=gbm --no-sandbox --load-apps=/opt/google/chrome/remote/samples/overlay-video/ --ozone-use-surfaceless --ozone-test-single-overlay-support
./chrome --ozone-platform=gbm --ozone-use-surfaceless --user-data-dir=/home/chronos --no-sandbox --ozone-test-single-overlay-support --login-manager
```

## Flow
### Get overlay
* Browser compositor
```
#1 0x7f433521055a cc::OverlayStrategyCommon::GetCandidateQuadInfo()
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