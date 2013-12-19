# Browser process
* receive events
```
base::debug::StackTrace::StackTrace()
content::InputRouterImpl::SimulateTouchGestureWithMouse()
content::InputRouterImpl::SendMouseEvent()
content::RenderWidgetHostImpl::ForwardMouseEventWithLatencyInfo()
content::RenderWidgetHostImpl::ForwardMouseEvent()
content::RenderViewHostImpl::ForwardMouseEvent()
content::RenderWidgetHostViewAura::OnMouseEvent()
ui::EventTarget::OnEvent()
ui::EventDispatcher::DispatchEvent()
ui::EventDispatcher::ProcessEvent()
ui::EventDispatcherDelegate::DispatchEventToTarget()
ui::EventDispatcherDelegate::DispatchEvent()
aura::RootWindow::DispatchMouseEventToTarget()
aura::RootWindow::DispatchMouseEventImpl()
aura::RootWindow::OnHostMouseEventImpl()
aura::RootWindow::OnHostMouseEvent()
views::DesktopRootWindowHostX11::Dispatch()
base::MessagePumpX11::Dispatch()
base::MessagePumpX11::ProcessXEvent()
base::MessagePumpX11::DispatchXEvents()
base::(anonymous namespace)::XSourceDispatch()
g_main_context_dispatch
<unknown>
g_main_context_iteration
base::MessagePumpGlib::RunWithDispatcher()
base::MessageLoop::RunInternal()
base::RunLoop::Run()
content::BrowserMainLoop::MainMessageLoopRun()
content::BrowserMainLoop::RunMainMessageLoopParts()
content::BrowserMainRunnerImpl::Run()
ShellBrowserMain()
content::ShellMainDelegate::RunProcess()
content::RunNamedProcessTypeMain()
content::ContentMainRunnerImpl::Run()
content::ContentMain()
main
__libc_start_main
```

# Render process
## event thread

* receive events
```
content::InputEventFilter::OnMessageReceived()
IPC::ChannelProxy::Context::TryFilters()
IPC::SyncChannel::SyncContext::OnMessageReceived()
IPC::internal::ChannelReader::DispatchInputData()
IPC::internal::ChannelReader::ProcessIncomingMessages()
IPC::Channel::ChannelImpl::OnFileCanReadWithoutBlocking()
base::MessagePumpLibevent::FileDescriptorWatcher::OnFileCanReadWithoutBlocking()
base::MessagePumpLibevent::OnLibeventNotification()
event_base_loop
base::MessagePumpLibevent::Run()
base::MessageLoop::RunInternal()
base::RunLoop::Run()
base::MessageLoop::Run()
base::Thread::ThreadMain()
base::(anonymous namespace)::ThreadFunc()
start_thread
```

## impl thread
### pinch simulation
* --force-compositing-mode --enable-threaded-compositing --simulate-touch-screen-with-mouse --enable-pinch
```
cc::LayerTreeHostImpl::ScrollBegin()
content::InputHandlerProxy::HandleInputEvent()
content::InputHandlerProxy::HandleInputEventWithLatencyInfo()
content::InputHandlerManager::HandleInputEvent()
content::InputEventFilter::ForwardToHandler()
base::MessageLoop::RunTask()
base::MessageLoop::DeferOrRunPendingTask()
base::MessageLoop::DoWork()
base::MessagePumpDefault::Run()
base::MessageLoop::RunInternal()
base::RunLoop::Run()
base::MessageLoop::Run()
base::Thread::ThreadMain()
base::(anonymous namespace)::ThreadFunc()
start_thread
```

### XI2.1 pinch zoom in tizen
* same to above, but more detail.
```
[0515/125850:FATAL:layer_tree_host_impl.cc(1956)] Check failed: !CurrentlyScrollingLayer().
cc::LayerTreeHostImpl::ScrollBegin()
content::InputHandlerProxy::HandleInputEvent()
content::InputHandlerProxy::HandleInputEventWithLatencyInfo()
content::InputHandlerManager::HandleInputEvent()
base::internal::RunnableAdapter<>::Run()
base::internal::InvokeHelper<>::MakeItSo()
base::internal::Invoker<>::Run()
base::Callback<>::Run()
content::InputEventFilter::ForwardToHandler()
base::internal::RunnableAdapter<>::Run()
base::internal::InvokeHelper<>::MakeItSo()
base::internal::Invoker<>::Run()
base::Callback<>::Run()
base::MessageLoop::RunTask()
base::MessageLoop::DeferOrRunPendingTask()
base::MessageLoop::DoWork()
base::MessagePumpDefault::Run()
base::MessageLoop::RunInternal()
base::MessageLoop::RunHandler()
base::RunLoop::Run()
base::MessageLoop::Run()
base::Thread::Run()
base::Thread::ThreadMain()
base::(anonymous namespace)::ThreadFunc()
start_thread
```