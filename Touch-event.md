# initialize
```
ui::TouchFactory::UpdateDeviceList()
ui::TouchFactory::TouchFactory()
ui::TouchFactory::GetInstance()
views::DesktopRootWindowHostX11::InitX11Window()
views::DesktopRootWindowHostX11::Init()
views::DesktopNativeWidgetAura::InitNativeWidget()
views::Widget::Init()
xwalk::NativeAppWindowViews::NativeAppWindowViews()
xwalk::NativeAppWindow::Create()
xwalk::Runtime::AttachWindow()
xwalk::Runtime::AttachDefaultWindow()
xwalk::Runtime::CreateWithDefaultWindow()
xwalk::XWalkBrowserMainParts::PreMainMessageLoopRun()
content::BrowserMainLoop::PreMainMessageLoopRun()
base::internal::Invoker<>::Run()
content::StartupTaskRunner::RunAllTasksNow()
content::BrowserMainLoop::CreateStartupTasks()
content::BrowserMainRunnerImpl::Initialize()
content::BrowserMain()
content::RunNamedProcessTypeMain()
content::ContentMainRunnerImpl::Run()
content::ContentMain()
main
```
Code
```
void TouchFactory::UpdateDeviceList(Display* display) {
  // Detect touch devices.
  ...
  // Instead of asking X for the list of devices all the time, let's maintain a
  // list of pointer devices we care about.
  // It should not be necessary to select for slave devices. XInput2 provides
  // enough information to the event callback to decide which slave device
  // triggered the event, thus decide whether the 'pointer event' is a
  // 'mouse event' or a 'touch event'.
  // However, on some desktops, some events from a master pointer are
  // not delivered to the client. So we select for slave devices instead.
  // If the touch device has 'GrabDevice' set and 'SendCoreEvents' unset (which
  // is possible), then the device is detected as a floating device, and a
  // floating device is not connected to a master device. So it is necessary to
  // also select on the floating devices.
  pointer_device_lookup_.reset();
  XIDeviceList xi_dev_list =
      DeviceListCacheX::GetInstance()->GetXI2DeviceList(display);
  for (int i = 0; i < xi_dev_list.count; i++) {
    XIDeviceInfo* devinfo = xi_dev_list.devices + i;
    if (devinfo->use == XIFloatingSlave || devinfo->use == XISlavePointer) {
#if defined(USE_XI2_MT)
      for (int k = 0; k < devinfo->num_classes; ++k) {
        XIAnyClassInfo* xiclassinfo = devinfo->classes[k];
        if (xiclassinfo->type == XITouchClass) {
          XITouchClassInfo* tci =
              reinterpret_cast<XITouchClassInfo *>(xiclassinfo);
          // Only care direct touch device (such as touch screen) right now
          if (tci->mode == XIDirectTouch) {
            touch_device_lookup_[devinfo->deviceid] = true;
            touch_device_list_[devinfo->deviceid] = true;
            touch_device_available_ = true;
          }
        }
      }
#endif
      pointer_device_lookup_[devinfo->deviceid] = true;
    }
  }
}
```

# Receive and convert XEvent

```
ui::TouchEvent::TouchEvent()
views::DesktopRootWindowHostX11::Dispatch()
base::MessagePumpX11::Dispatch()
base::MessagePumpX11::ProcessXEvent()
base::MessagePumpX11::DispatchXEvents()
base::(anonymous namespace)::XSourceDispatch()
g_main_context_dispatch
g_main_context_iterate.clone.5
g_main_context_iteration
base::MessagePumpGlib::RunWithDispatcher()
base::MessagePumpGlib::Run()
base::MessageLoop::RunInternal()
base::RunLoop::Run()
content::BrowserMainLoop::MainMessageLoopRun()
content::BrowserMainLoop::RunMainMessageLoopParts()
content::BrowserMainRunnerImpl::Run()
content::BrowserMain()
content::RunNamedProcessTypeMain()
content::ContentMainRunnerImpl::Run()
content::ContentMain()
main
```

How to decide whether GenericEvent is touch event or mouse event.
```
bool DesktopRootWindowHostX11::Dispatch(const base::NativeEvent& event) {
  ...
    case GenericEvent: {
      ui::TouchFactory* factory = ui::TouchFactory::GetInstance();
      if (!factory->ShouldProcessXI2Event(xev))
        break;

      ui::EventType type = ui::EventTypeFromNative(xev);
      XEvent last_event;
      int num_coalesced = 0;

      switch (type) {
        case ui::ET_TOUCH_MOVED:
        case ui::ET_TOUCH_PRESSED:
        case ui::ET_TOUCH_RELEASED: {
          ui::TouchEvent touchev(xev);
          root_window_host_delegate_->OnHostTouchEvent(&touchev);
          break;
        }
        case ui::ET_MOUSE_MOVED:
        case ui::ET_MOUSE_DRAGGED:
        case ui::ET_MOUSE_PRESSED:
        case ui::ET_MOUSE_RELEASED:
  ...
}

EventType EventTypeFromNative(const base::NativeEvent& native_event) {
  ...
    case GenericEvent: {
      TouchFactory* factory = TouchFactory::GetInstance();
      if (!factory->ShouldProcessXI2Event(native_event))
        return ET_UNKNOWN;

      XIDeviceEvent* xievent =
          static_cast<XIDeviceEvent*>(native_event->xcookie.data);

      if (factory->IsTouchDevice(xievent->sourceid))
        return GetTouchEventType(native_event);
  ...
}

ui::EventType GetTouchEventType(const base::NativeEvent& native_event) {
  XIDeviceEvent* event =
      static_cast<XIDeviceEvent*>(native_event->xcookie.data);
#if defined(USE_XI2_MT)
  switch(event->evtype) {
    case XI_TouchBegin:
      return TouchEventIsGeneratedHack(native_event) ? ui::ET_UNKNOWN :
                                                       ui::ET_TOUCH_PRESSED;
    case XI_TouchUpdate:
      return TouchEventIsGeneratedHack(native_event) ? ui::ET_UNKNOWN :
                                                       ui::ET_TOUCH_MOVED;
    case XI_TouchEnd:
      return TouchEventIsGeneratedHack(native_event) ? ui::ET_TOUCH_CANCELLED :
                                                       ui::ET_TOUCH_RELEASED;
  }
#endif  // defined(USE_XI2_MT)

  DCHECK(ui::TouchFactory::GetInstance()->IsTouchDevice(event->sourceid));
  switch (event->evtype) {
    case XI_ButtonPress:
      return ui::ET_TOUCH_PRESSED;
    case XI_ButtonRelease:
      return ui::ET_TOUCH_RELEASED;
    case XI_Motion:
      if (GetButtonMaskForX2Event(event))
        return ui::ET_TOUCH_MOVED;
      return ui::ET_UNKNOWN;
    default:
      NOTREACHED();
  }
  return ui::ET_UNKNOWN;
}
```

# Gesture
```
ui::GestureSequence::ProcessTouchEventForGesture()
ui::GestureRecognizerImpl::ProcessTouchEventForGesture()
aura::RootWindow::ProcessedTouchEvent()
content::RenderWidgetHostViewAura::ProcessAckedTouchEvent()
content::RenderWidgetHostImpl::OnTouchEventAck()
content::ImmediateInputRouter::OnTouchEventAck()
content::TouchEventQueue::PopTouchEventToClient()
content::TouchEventQueue::ProcessTouchAck()
content::ImmediateInputRouter::ProcessInputEventAck()
content::ImmediateInputRouter::OnInputEventAck()
content::ImmediateInputRouter::OnMessageReceived()
content::RenderWidgetHostImpl::OnMessageReceived()
content::RenderViewHostImpl::OnMessageReceived()
content::RenderProcessHostImpl::OnMessageReceived()
IPC::ChannelProxy::Context::OnDispatchMessage()
base::internal::Invoker<>::Run()
base::MessageLoop::RunTask()
base::MessageLoop::DeferOrRunPendingTask()
base::MessageLoop::DoWork()
base::MessagePumpGlib::HandleDispatch()
base::(anonymous namespace)::WorkSourceDispatch()
g_main_context_dispatch
g_main_context_iterate.clone.5
g_main_context_iteration
base::MessagePumpGlib::RunWithDispatcher()
base::MessagePumpGlib::Run()
base::MessageLoop::RunInternal()
base::RunLoop::Run()
content::BrowserMainLoop::MainMessageLoopRun()
content::BrowserMainLoop::RunMainMessageLoopParts()
content::BrowserMainRunnerImpl::Run()
content::BrowserMain()
content::RunNamedProcessTypeMain()
content::ContentMainRunnerImpl::Run()
content::ContentMain()
main
```