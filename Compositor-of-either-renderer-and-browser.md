# Which compositor exists?
Aura makes browser process also use compositor. Let's classify which class is used in which case.

## In renderer process
* RenderWidget owns RenderWidgetCompositor that is created by initializeLayerTreeView()
* RenderWidgetCompositor owns cc::LayerTreeHost

## In browser process when Aura is turned on
* [Desktop]RootWindowHost owns aura::RootWindow
* aura::RootWindow owns ui::Compositor
* ui::Compositor owns cc::LayerTreeHost

## Overview
* render process: RenderWidget -> RenderWidgetCompositor : LayerTreeHostClient -> LayerTreeHost
* browser process: RootWindow -> Compositor : LayerTreeHostClient -> LayerTreeHost

* important relationship
 * LayerTreeHost -> ThreadProxy : LayerTreeHostImplClient -> LayerTreeHostImpl
 * LayerTreeHost -> ThreadProxy : SchedulerClient -> Scheduler

# OutputSurface lifecycle

## Make accelerated surface or disable accelerated compositing
* WebViewImpl try to create compositor or disable accelerated compositing
```
void WebViewImpl::setIsAcceleratedCompositingActive(bool active)
{
  ...
        m_client->initializeLayerTreeView();
        m_layerTreeView = m_client->layerTreeView();
        if (m_layerTreeView) {
            m_layerTreeView->setRootLayer(*m_rootLayer);
            ...
        } else {
            m_isAcceleratedCompositingActive = false;
            m_client->didDeactivateCompositor();
            m_compositorCreationFailed = true;
        }
  ...
}
```

* RenderWidget::initializeLayerTreeView() fails if creating OutputSurface fails.
```
void RenderWidget::initializeLayerTreeView() {
  compositor_ = RenderWidgetCompositor::Create(
      this, is_threaded_compositing_enabled_);
  if (!compositor_)
    return;

  compositor_->setViewportSize(size_, physical_backing_size_);
  if (init_complete_)
    compositor_->setSurfaceReady();
}

scoped_ptr<RenderWidgetCompositor> RenderWidgetCompositor::Create(
    RenderWidget* widget,
    bool threaded) {
  scoped_ptr<RenderWidgetCompositor> compositor(
      new RenderWidgetCompositor(widget, threaded));

  CommandLine* cmd = CommandLine::ForCurrentProcess();
  cc::LayerTreeSettings settings;
  settings.throttle_frame_production =
      !cmd->HasSwitch(switches::kDisableGpuVsync);
  // settings...

  if (!compositor->initialize(settings))
    return scoped_ptr<RenderWidgetCompositor>();

  return compositor.Pass();
}

bool RenderWidgetCompositor::initialize(cc::LayerTreeSettings settings) {
  scoped_refptr<base::MessageLoopProxy> compositor_message_loop_proxy =
      RenderThreadImpl::current()->compositor_message_loop_proxy();
  layer_tree_host_ = cc::LayerTreeHost::Create(
      this, NULL, settings, compositor_message_loop_proxy);
  return layer_tree_host_;
}

bool LayerTreeHost::Initialize(
    scoped_refptr<base::SingleThreadTaskRunner> impl_task_runner) {
  if (impl_task_runner.get())
    return InitializeProxy(ThreadProxy::Create(this, impl_task_runner));
  else
    return InitializeProxy(SingleThreadProxy::Create(this));
}

bool LayerTreeHost::InitializeProxy(scoped_ptr<Proxy> proxy) {
  TRACE_EVENT0("cc", "LayerTreeHost::InitializeForReal");

  scoped_ptr<OutputSurface> output_surface(CreateOutputSurface());
  if (!output_surface)
    return false; // HERE!!! CAN FAIL!!!!

  proxy_ = proxy.Pass();
  proxy_->Start(output_surface.Pass());
  return true;
}

void ThreadProxy::Start(scoped_ptr<OutputSurface> first_output_surface) {
  DCHECK(IsMainThread());
  DCHECK(Proxy::HasImplThread());
  DCHECK(first_output_surface);

  // Create LayerTreeHostImpl.
  DebugScopedSetMainThreadBlocked main_thread_blocked(this);
  CompletionEvent completion;
  Proxy::ImplThreadTaskRunner()->PostTask(
      FROM_HERE,
      base::Bind(&ThreadProxy::InitializeImplOnImplThread,
                 base::Unretained(this),
                 &completion));
  completion.Wait();

  main_thread_weak_ptr_ = weak_factory_.GetWeakPtr();
  first_output_surface_ = first_output_surface.Pass();

  started_ = true;
}

void ThreadProxy::InitializeImplOnImplThread(CompletionEvent* completion) {
  TRACE_EVENT0("cc", "ThreadProxy::InitializeImplOnImplThread");
  DCHECK(IsImplThread());
  layer_tree_host_impl_ = layer_tree_host_->CreateLayerTreeHostImpl(this);
  const LayerTreeSettings& settings = layer_tree_host_->settings();
  SchedulerSettings scheduler_settings;
  scheduler_settings.deadline_scheduling_enabled =
      settings.deadline_scheduling_enabled;
  scheduler_settings.impl_side_painting = settings.impl_side_painting;
  scheduler_settings.timeout_and_draw_when_animation_checkerboards =
      settings.timeout_and_draw_when_animation_checkerboards;
  scheduler_settings.maximum_number_of_failed_draws_before_draw_is_forced_ =
      settings.maximum_number_of_failed_draws_before_draw_is_forced_;
  scheduler_settings.using_synchronous_renderer_compositor =
      settings.using_synchronous_renderer_compositor;
  scheduler_settings.throttle_frame_production =
      settings.throttle_frame_production;
  scheduler_on_impl_thread_ = Scheduler::Create(this, scheduler_settings);
  scheduler_on_impl_thread_->SetVisible(layer_tree_host_impl_->visible());

  impl_thread_weak_ptr_ = weak_factory_on_impl_thread_.GetWeakPtr();
  completion->Signal();
}
```

## What's happen when creating OutputSurface
### what is OutputSurface
* It is something like GraphicsContext3D for LayerTreeHost
* OutputSurface own ContextProvider that owns WebGraphicsContext3D

### in render process
* LayerTreeHost::CreateOutputSurface() -> RenderWidgetCompositor::CreateOutputSurface() -> RenderWidget::CreateOutputSurface()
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
    /// CAN FAIL!!!! ONLY Renderer can fail.
    if (!command_line.HasSwitch(switches::kEnableSoftwareCompositing))
      return scoped_ptr<cc::OutputSurface>();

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
* LayerTreeHost::CreateOutputSurface() -> Compositor::CreateOutputSurface() -> GpuProcessTransportFactory::CreateOutputSurface()
```
scoped_ptr<cc::OutputSurface> GpuProcessTransportFactory::CreateOutputSurface(
    ui::Compositor* compositor) {
  ...

  scoped_refptr<ContextProviderCommandBuffer> context_provider;
  ...

  CommandLine* command_line = CommandLine::ForCurrentProcess();
  if (!command_line->HasSwitch(switches::kUIEnableSoftwareCompositing)) {
    context_provider = ContextProviderCommandBuffer::Create(
        GpuProcessTransportFactory::CreateContextCommon(
            swap_client_weak_ptr,
            data->surface_id),
            "Compositor");
  }

  // Software surface
  if (!context_provider.get()) {
    scoped_ptr<SoftwareBrowserCompositorOutputSurface> surface =
        SoftwareBrowserCompositorOutputSurface::Create(
            CreateSoftwareOutputDevice(compositor));
    return surface.PassAs<cc::OutputSurface>();
  }

  ...

  scoped_ptr<BrowserCompositorOutputSurface> surface(
      new BrowserCompositorOutputSurface(
          context_provider,
          per_compositor_data_[compositor]->surface_id,
          &output_surface_map_,
          base::MessageLoopProxy::current().get(),
          compositor->AsWeakPtr()));
  ...
  return surface.PassAs<cc::OutputSurface>();
}
```

### NOTE: Failure of OutputSurface creation.
* If Browser process fails, it creates SoftwareBrowserCompositorOutputSurface.
* If Render process fails and !kEnableSoftwareCompositing, it does not create OutputSurface.
 * and Render process does not do accelerated compositing.

## What's happen when creating ContextProviderCommandBuffer
* OutputSurface -> ContextProviderCommandBuffer -> WebGraphicsContext3DCommandBufferImpl -> GLES2Implementation
* Under WebGraphicsContext3D, refer to [How GPU Process work in multi process](http://luxtella.blogspot.com/2013/07/how-gpu-process-work-in-multi-process.html)

```
scoped_ptr<cc::OutputSurface> RenderWidget::CreateOutputSurface(bool fallback) {
  ...
  scoped_refptr<ContextProviderCommandBuffer> context_provider;
  if (!fallback) {
    context_provider = ContextProviderCommandBuffer::Create(
        CreateGraphicsContext3D(attributes),
        "RenderCompositor");
  }
  ...
}

scoped_ptr<WebGraphicsContext3DCommandBufferImpl>
RenderWidget::CreateGraphicsContext3D(
    const WebKit::WebGraphicsContext3D::Attributes& attributes) {
  ...
  scoped_ptr<WebGraphicsContext3DCommandBufferImpl> context(
      new WebGraphicsContext3DCommandBufferImpl(
          surface_id(),
          GetURLForGraphicsContext3D(),
          gpu_channel_host.get(),
          swap_client,
          attributes,
          false /* bind generates resources */,
          limits));
  return context.Pass();
}
```

## How impl thread get ownership of gl context.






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