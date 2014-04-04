# Overview
* skia ganesh uses GLES2Implementation using GrGLInterface.
 * how to register function pointer: gl_bindings_skia_cmd_buffer.cc
 * how to make GrContext for skia: grcontext_for_webgraphicscontext3d.cc
* skia ganesh cleans up resources when client calls GrContext::contextDestroyed()
 * see GrContextForWebGraphicsContext3D::~GrContextForWebGraphicsContext3D()

# Call seq
* I analyze following unittests
* `./out/Release/cc_unittests --gtest_filter=GLRendererPixelTestWithBackgroundFilter.InvertFilter`

## GLRenderer::ApplyImageFilter

### code
```
static SkBitmap ApplyImageFilter(GLRenderer* renderer,
                                 ...) {
      ...
// prepare source texture using texture belonging to ResourceProvider
      skia::RefPtr<GrTexture> texture =
          skia::AdoptRef(offscreen_contexts->GrContext()->wrapBackendTexture(
              backend_texture_description));
      ...
      // Place the platform texture inside an SkBitmap.
      SkBitmap source;
      source.setConfig(info);
      skia::RefPtr<SkGrPixelRef> pixel_ref =
          skia::AdoptRef(new SkGrPixelRef(info, texture.get()));
      source.setPixelRef(pixel_ref.get());

// Make GPU SkCanvas
      // Create a scratch texture for backing store.
      GrAutoScratchTexture scratch_texture(
          offscreen_contexts->GrContext(), desc, GrContext::kExact_ScratchTexMatch);
      SkAutoTUnref<GrTexture> backing_store(scratch_texture.detach());

      // Create a device and canvas using that backing store.
      SkGpuDevice device(offscreen_contexts->GrContext(), backing_store.get());
      SkCanvas canvas(&device);
      ...
// Draw source to SkCanvas
// Intermediate texture is created inside here
      canvas.drawSprite(source, 0, 0, &paint);
      ...
}
```

## call stack
```
// SkCanvas texture creation
gpu::gles2::GLES2Implementation::GenTexturesHelper()
gpu::gles2::GLES2Implementation::GenTextures()
GrGpuGL::onCreateTexture()
GrGpu::createTexture()
create_scratch_texture()
GrContext::lockAndRefScratchTexture()
cc::ApplyImageFilter()
cc::GLRenderer::GetBackgroundWithFilters()
cc::GLRenderer::DrawRenderPassQuad()
cc::GLRenderer::DoDrawQuad()
cc::DirectRenderer::DrawRenderPass()
cc::DirectRenderer::DrawFrame()
cc::PixelTest::RunPixelTestWithReadbackTarget()
cc::(anonymous namespace)::GLRendererPixelTestWithBackgroundFilter_InvertFilter_Test::TestBody()
testing::Test::Run()
testing::TestInfo::Run()
testing::TestCase::Run()
testing::internal::UnitTestImpl::RunAllTests()
testing::UnitTest::Run()
base::TestSuite::Run()
base::(anonymous namespace)::LaunchUnitTestsInternal()
main

// intermediate texture creation.
gpu::gles2::GLES2Implementation::GenTexturesHelper()
gpu::gles2::GLES2Implementation::GenTextures()
GrGpuGL::onCreateTexture()
GrGpu::createTexture()
create_scratch_texture()
GrContext::lockAndRefScratchTexture()
SkGpuDevice::onCreateDevice()
SkDeviceImageFilterProxy::createDevice()
SkColorFilterImageFilter::onFilterImage()
SkCanvas::drawSprite()
cc::ApplyImageFilter()
...

// intermediate texture deletion
gpu::gles2::GLES2Implementation::DeleteTexturesHelper()
GrGLTexID::~GrGLTexID()
GrGLRenderTarget::onRelease()
GrResource::release()
GrGLRenderTarget::~GrGLRenderTarget()
GrTexture::~GrTexture()
GrGLTexture::~GrGLTexture()
GrResourceCache::deleteResource()
GrResourceCache::internalPurge()
GrResourceCache::purgeAsNeeded()
GrResourceCache::purgeAllUnlocked()
GrContext::freeGpuResources()
cc::TestInProcessContextProvider::~TestInProcessContextProvider()
cc::TestInProcessContextProvider::~TestInProcessContextProvider()
cc::PixelTest::TearDownRenderer()
testing::Test::Run()
...

// SkCanvas texture leak because of gr_context_->contextDestroyed()
GrGLTexID::abandon()
GrGLRenderTarget::onAbandon()
GrResource::abandon()
GrGpu::abandonResources()
GrGpuGL::abandonResources()
GrContext::contextDestroyed()
cc::TestInProcessContextProvider::~TestInProcessContextProvider()
cc::TestInProcessContextProvider::~TestInProcessContextProvider()
cc::PixelTest::TearDownRenderer()
testing::Test::Run()
...
```