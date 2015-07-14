# Run
* ppapi
 * build `./build.sh out_nacl/Release/ ppapi_tests`
 * run `./out_nacl/Release/chrome --register-pepper-plugins="/home/dshwang/chromium/src/out_nacl/Release/libppapi_tests.so;application/x-ppapi-tests" --enable-pepper-testing ./ppapi/tests/test_case.html`
 * e.g. `./ppapi/tests/test_graphics_3d.cc`
* ppapi_nacl
 * build
  * `./build.sh out_nacl/Release/ ppapi_nacl_tests`
 * run `./out_nacl/Release/chrome --register-pepper-plugins="/home/dshwang/chromium/src/out_nacl/Release/libppapi_tests.so;application/x-ppapi-tests" --enable-pepper-testing ./ppapi/tests/test_case.html`
 * e.g. `./native_client_sdk/src/examples/api/graphics_3d/graphics_3d.cc`

# Browser process
* per Render process
```
#1 0x7f855ce1f06c content::RenderProcessHostImpl::CreateMessageFilters()
#2 0x7f855ce21292 content::RenderProcessHostImpl::Init()
#3 0x7f855cc9f217 content::RenderFrameHostManager::InitRenderView()
#4 0x7f855cca445b content::RenderFrameHostManager::Navigate()
#5 0x7f855cc8f884 content::NavigatorImpl::NavigateToEntry()
#6 0x7f855cc851ae content::NavigationControllerImpl::NavigateToPendingEntryInternal()
#7 0x7f855cc85433 content::NavigationControllerImpl::NavigateToPendingEntry()
#8 0x7f855cc85a67 content::NavigationControllerImpl::LoadEntry()
#9 0x7f855cc85d9a content::NavigationControllerImpl::LoadURLWithParams()
#10 0x7f855cc8263b content::NavigationControllerImpl::LoadURL()
#11 0x7f855faa203b extensions::ExtensionHost::LoadInitialURL()
#12 0x7f855faa20fb extensions::ExtensionHost::CreateRenderViewNow()
#13 0x7f85605cd7d2 extensions::SerialExtensionHostQueue::ProcessOneHost()
#14 0x7f8559a5f252 base::debug::TaskAnnotator::RunTask()
#15 0x7f8559a87a16 base::MessageLoop::RunTask()
#16 0x7f8559a87e71 base::MessageLoop::DeferOrRunPendingTask()
#17 0x7f8559a8866a base::MessageLoop::DoWork()
#18 0x7f8559a4bfc1 base::MessagePumpGlib::Run()
#19 0x7f8559a8a987 base::MessageLoop::RunHandler()
#20 0x7f8559aa9368 base::RunLoop::Run()
#21 0x7f855f140484 ChromeBrowserMainParts::MainMessageLoopRun()
#22 0x7f855cbd0944 content::BrowserMainLoop::RunMainMessageLoopParts()
#23 0x7f855cbd39a1 content::BrowserMainRunnerImpl::Run()
#24 0x7f855cbcb851 content::BrowserMain()
#25 0x7f855cb426dc content::RunNamedProcessTypeMain()
#26 0x7f855cb427dc content::ContentMainRunnerImpl::Run()
#27 0x7f855cb419e1 content::ContentMain()
#28 0x7f855ee6e90a ChromeMain
```

* gpu process
```
#1 0x7fcbdd2afa43 content::BrowserChildProcessHostImpl::BrowserChildProcessHostImpl()
#2 0x7fcbdd3c228c content::GpuProcessHost::GpuProcessHost()
#3 0x7fcbdd3c2581 content::GpuProcessHost::Get()
#4 0x7fcbdd3a6e3d content::BrowserGpuChannelHostFactory::EstablishRequest::EstablishOnIO()
#5 0x7fcbda146252 base::debug::TaskAnnotator::RunTask()
#6 0x7fcbda16ea16 base::MessageLoop::RunTask()
#7 0x7fcbda16ee71 base::MessageLoop::DeferOrRunPendingTask()
#8 0x7fcbda16f66a base::MessageLoop::DoWork()
#9 0x7fcbda133630 base::MessagePumpLibevent::Run()
#10 0x7fcbda171987 base::MessageLoop::RunHandler()
#11 0x7fcbda190368 base::RunLoop::Run()
#12 0x7fcbda16e692 base::MessageLoop::Run()
#13 0x7fcbdd2c2de5 content::BrowserThreadImpl::IOThreadRun()
#14 0x7fcbdd2c2eeb content::BrowserThreadImpl::Run()
#15 0x7fcbda1b5b48 base::Thread::ThreadMain()
#16 0x7fcbda1b037b base::(anonymous namespace)::ThreadFunc()
#17 0x7fcbd5abe6aa start_thread
```

* ppapi process
```
#1 0x7ff0dda66a43 content::BrowserChildProcessHostImpl::BrowserChildProcessHostImpl()
#2 0x7ff0de099fe7 content::PpapiPluginProcessHost::PpapiPluginProcessHost()
#3 0x7ff0de09a24c content::PpapiPluginProcessHost::CreatePluginHost()
#4 0x7ff0de096190 content::PluginServiceImpl::FindOrStartPpapiPluginProcess()
#5 0x7ff0de0964de content::PluginServiceImpl::OpenChannelToPpapiPlugin()
#6 0x7ff0ddcb7ced content::RenderMessageFilter::OnMessageReceived()
#7 0x7ff0dd9e313f content::BrowserMessageFilter::Internal::OnMessageReceived()
#8 0x7ff0d9b145be IPC::(anonymous namespace)::TryFiltersImpl()
#9 0x7ff0d9b08c4e IPC::ChannelProxy::Context::TryFilters()
#10 0x7ff0d9b08dc1 IPC::ChannelProxy::Context::OnMessageReceived()
#11 0x7ff0d9b0a24d IPC::internal::ChannelReader::DispatchInputData()
#12 0x7ff0d9b0a76b IPC::internal::ChannelReader::ProcessIncomingMessages()
#13 0x7ff0d9b06e82 IPC::ChannelPosix::OnFileCanReadWithoutBlocking()
#14 0x7ff0da8db678 base::MessagePumpLibevent::FileDescriptorWatcher::OnFileCanReadWithoutBlocking()
#15 0x7ff0da8dba84 base::MessagePumpLibevent::OnLibeventNotification()
#16 0x7ff0da991ff3 event_base_loop
#17 0x7ff0da8da755 base::MessagePumpLibevent::Run()
#18 0x7ff0da918987 base::MessageLoop::RunHandler()
#19 0x7ff0da937368 base::RunLoop::Run()
#20 0x7ff0da915692 base::MessageLoop::Run()
#21 0x7ff0dda79de5 content::BrowserThreadImpl::IOThreadRun()
#22 0x7ff0dda79eeb content::BrowserThreadImpl::Run()
#23 0x7ff0da95cb48 base::Thread::ThreadMain()
#24 0x7ff0da95737b base::(anonymous namespace)::ThreadFunc()
#25 0x7ff0d7a3a6aa start_thread
```

* nacl process
```
#1 0x7f47e9e79a43 content::BrowserChildProcessHostImpl::BrowserChildProcessHostImpl()
#2 0x7f47e9e79c23 content::BrowserChildProcessHost::Create()
#3 0x7f47ed30f26e nacl::NaClProcessHost::NaClProcessHost()
#4 0x7f47ed30c9f3 nacl::NaClHostMessageFilter::LaunchNaClContinuationOnIOThread()
#5 0x7f47ed30cd5a nacl::NaClHostMessageFilter::OnLaunchNaCl()
#6 0x7f47ed30cfaa nacl::NaClHostMessageFilter::OnMessageReceived()
#7 0x7f47e9df613f content::BrowserMessageFilter::Internal::OnMessageReceived()
#8 0x7f47e5f275be IPC::(anonymous namespace)::TryFiltersImpl()
#9 0x7f47e5f1bc4e IPC::ChannelProxy::Context::TryFilters()
#10 0x7f47e5f1bdc1 IPC::ChannelProxy::Context::OnMessageReceived()
#11 0x7f47e5f1d24d IPC::internal::ChannelReader::DispatchInputData()
#12 0x7f47e5f1d76b IPC::internal::ChannelReader::ProcessIncomingMessages()
#13 0x7f47e5f19e82 IPC::ChannelPosix::OnFileCanReadWithoutBlocking()
#14 0x7f47e6cee678 base::MessagePumpLibevent::FileDescriptorWatcher::OnFileCanReadWithoutBlocking()
#15 0x7f47e6ceea84 base::MessagePumpLibevent::OnLibeventNotification()
#16 0x7f47e6da4ff3 event_base_loop
#17 0x7f47e6ced755 base::MessagePumpLibevent::Run()
#18 0x7f47e6d2b987 base::MessageLoop::RunHandler()
#19 0x7f47e6d4a368 base::RunLoop::Run()
#20 0x7f47e6d28692 base::MessageLoop::Run()
#21 0x7f47e9e8cde5 content::BrowserThreadImpl::IOThreadRun()
#22 0x7f47e9e8ceeb content::BrowserThreadImpl::Run()
#23 0x7f47e6d6fb48 base::Thread::ThreadMain()
#24 0x7f47e6d6a37b base::(anonymous namespace)::ThreadFunc()
#25 0x7f47e3e4d6aa start_thread
```