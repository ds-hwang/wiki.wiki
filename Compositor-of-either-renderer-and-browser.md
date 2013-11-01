# Which compositor exists?
Aura makes browser process also use compositor. Let's classify which class is used in which case.

## In renderer process
* RenderWidget owns RenderWidgetCompositor that is created by initializeLayerTreeView()
* RenderWidgetCompositor owns cc::LayerTreeHost

## In browser process when Aura is turned on
* [Desktop]RootWindowHost owns aura::RootWindow
* aura::RootWindow owns ui::Compositor
* ui::Compositor owns cc::LayerTreeHost


# Create GLContext and GLSurface

## Which GLSurface is used in each case.

summary Surface type
GTK

### 1. Renderer Process
* GTK
XWindow surface. See http://luxtella.blogspot.com/2013/05/how-gpu-process-draws-contents-on.html
```
gfx::GLSurfaceHandle RenderWidgetHostViewGtk::GetCompositingSurface() {
  if (compositing_surface_ == gfx::kNullPluginWindow) {
    GtkNativeViewManager* manager = GtkNativeViewManager::GetInstance();
    gfx::NativeViewId view_id = GetNativeViewId();
  }
  return gfx::GLSurfaceHandle(compositing_surface_, gfx::NATIVE_TRANSPORT);
}
```
This surface type

* Aura


LayerTreeHost want OutputSurface

what is OutputSurface

It is something like GraphicsContext3D for LayerTreeHost
OutputSurface own ContextProvider that owns WebGraphicsContext3D

LayerTreeHost requests client to create OutputSurface.
In renderer process

LayerTreeHost -> RenderWidgetCompositor -> RenderWidget::CreateOutputSurface
```
scoped_ptr<cc::OutputSurface> RenderWidget::CreateOutputSurface(bool fallback) {
  ...
  // 1. Create ContextProvider
  scoped_refptr<ContextProviderCommandBuffer> context_provider;
    context_provider = ContextProviderCommandBuffer::Create(
        CreateGraphicsContext3D(attributes),
        "RenderCompositor");

  uint32 output_surface_id = next_output_surface_id_++;
  if (!context_provider.get()) {
    // 2. Software fallback
    return scoped_ptr<cc::OutputSurface>(new CompositorOutputSurface(...
  }

  // 3. Create OutputSurface
  if (command_line.HasSwitch(switches::kEnableDelegatedRenderer) &&
      !command_line.HasSwitch(switches::kDisableDelegatedRenderer)) {
    DCHECK(is_threaded_compositing_enabled_);
    return scoped_ptr<cc::OutputSurface>(
        new DelegatedCompositorOutputSurface(
            routing_id(),
            output_surface_id,
            context_provider,
            scoped_ptr<cc::SoftwareOutputDevice>()));
  }
  if (command_line.HasSwitch(cc::switches::kCompositeToMailbox)) {
    return scoped_ptr<cc::OutputSurface>(
        new MailboxOutputSurface(
            routing_id(),
            output_surface_id,
            context_provider,
            scoped_ptr<cc::SoftwareOutputDevice>(),
            format));
  }
  bool use_swap_compositor_frame_message = false;
  return scoped_ptr<cc::OutputSurface>(
      new CompositorOutputSurface(
          routing_id(),
          output_surface_id,
          context_provider,
          scoped_ptr<cc::SoftwareOutputDevice>(),
          use_swap_compositor_frame_message));
}
```

### In browser process

LayerTreeHost -> Compositor -> GpuProcessTransportFactory::CreateOutputSurface


## How compositor know surface?

LayerTreeHost requests client to create OutputSurface.
Browser process : LayerTreeHost -> RenderWidgetCompositor -> RenderWidget::CreateOutputSurface

Renderer process: LayerTreeHost -> Compositor -> GpuProcessTransportFactory::CreateOutputSurface

In browser process when Aura is turned on

When platform surface is created

[Desktop]RootWindowHostX11 creates xwindow (a.k.a AcceleratedWidget)
RootWindow get AcceleratedWidget using RootWindowHost::GetAcceleratedWidget()
RootWindow pass AcceleratedWidget to ui::Compositor






OutputSurface and ImageTransportSurface