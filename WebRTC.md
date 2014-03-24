# command line

* WebRTC
```
> chrome --enable-usermedia-screen-capturing --ignore-gpu-blacklist --enable-experimental-web-platform-features
```

# creation

# frame delivery
```
on capture thread in browser process
#1 0x7fe9ac3c3203 content::VideoCaptureController::VideoCaptureDeviceClient::OnIncomingCapturedData()
#2 0x7fe9ad23f70c media::VideoCaptureDeviceLinux::OnCaptureTask()
#3 0x7fe9b09e272f base::MessageLoop::RunTask()
...
#13 0x7fe9a859b9cd clone

on io thread in browser process
#1 0x7f34e1abfd4d content::VideoCaptureHost::OnBufferReady()
#2 0x7f34e1abd5cf content::VideoCaptureController::DoIncomingCapturedVideoFrameOnIOThread()
#3 0x7f34e1abc1b4 base::internal::Invoker<>::Run()
...
#16 0x7f34ddc969cd clone

on io message thread in render process
#1 0x7feeb58f3873 content::VideoCapturerDelegate::OnFrameReady()
#2 0x7feeb57d9820 content::VideoCaptureImpl::OnBufferReceived()
#3 0x7feeb57dc5e7 content::VideoCaptureMessageFilter::OnBufferReceived()
#4 0x7feeb57dcaef content::VideoCaptureMessageFilter::OnMessageReceived()
#5 0x7feeb8e62ac5 IPC::ChannelProxy::Context::TryFilters()
...
#20 0x7feeb16a29cd clone

on capture(main) thread in render process
#1 0x7f405b428cdd content::WebMediaPlayerMS::OnFrameAvailable()
#2 0x7f405b54a666 content::RTCVideoRenderer::OnVideoFrame()
#3 0x7f405b532c98 content::MediaStreamVideoTrack::OnVideoFrame()
#4 0x7f405b53048f content::MediaStreamVideoSource::DeliverVideoFrame()
#5 0x7f405b52f309 content::VideoCapturerDelegate::OnFrameReadyOnCaptureThread()
#6 0x7f405b52f3b7 base::internal::Invoker<>::Run()
...
#19 0x7f4060ec4c08 ChromeMain
```