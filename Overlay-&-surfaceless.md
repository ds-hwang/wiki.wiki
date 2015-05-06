It's follow-up of [[Ozone egltest & GBM]]

# Relevant Flags
* --enable-hardware-overlays : if overlay is enable?
 * it's not enough to enable overlay because it needs overlay candidates. see next flag
 * BrowserCompositorOverlayCandidateValidatorOzone is created if conditions are met.
* --ozone-test-single-overlay-support : it includes above flags. it provides test OverlayCandidatesOzone, which is SingleOverlay. see GbmSurfaceFactory::GetOverlayCandidates()
* --enable-overlay-fullscreen-video : When video element become in fullscreen mode, Blink makes it layer.
* --ozone-use-surfaceless : Chromium did swapbuffer by itself via overlay plane switch instead of using eglSwapBuffer.
 * Browser process uses GpuSurfacelessBrowserCompositorOutputSurface instead of GpuBrowserCompositorOutputSurface.

# Overlay
## Initialization
