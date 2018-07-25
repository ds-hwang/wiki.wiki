# Linux generic
# libVA log
* `export LIBVA_TRACE=/home/chronos/user/Downloads/libva.log`

# mesa log
* `export MESA_DEBUG=1`
* `export INTEL_NO_HW=1`
* refer to [mesa envs](https://www.mesa3d.org/envvars.html)

# kernel drm
* `echo 0x3f > /sys/module/drm/parameters/debug`
* refer to [value options](https://elixir.bootlin.com/linux/v4.4/source/include/drm/drmP.h#L124)

## Get error state
* WIP this section
* When something happen
* `$ intel_error_decode /sys/kernel/debug/dri/0/i915_error_state`
* `aubinator_error_decode`

# ChromeOS
## hook up gdb to the gpu-process
* Edit `/etc/chromeos_dev.conf` and add `--disable-gpu-watchdog`. (so that when gdb breaks due to a problem you can step in/on and cause the gpu hang).
* Reboot
* Login to the system
* Start running the use case
* On your development setup inside chroot (this is assuming you successfully build eve)
  * `$ gdb-eve --board=eve --remote <ip addres of target system> --attach gpu-process`

## enable VLOG
* add `--vmodule=vaapi*=4,rtc*=4,gpu_video*=4` to `/etc/chrome_dev.conf` and restart ui

## power measurement
```
watch -n1 -d 'power_supply_info | grep "energy rate" 2>&1 | tee -a power.txt'
```

# thirdparty
## WebRTC
* capture ivf file
```
webrtc(master)> git diff
diff --git a/video/video_receive_stream.cc b/video/video_receive_stream.cc
index bf4038e..c49a20d 100644
--- a/video/video_receive_stream.cc
+++ b/video/video_receive_stream.cc
@@ -176,6 +176,7 @@ void VideoReceiveStream::Start() {
   if (decode_thread_.IsRunning())
     return;
 
+  EnableEncodedFrameRecording(rtc::CreatePlatformFile("/home/chronos/user/Downloads/received_stream.ivf"), 1000000000);
   bool protected_by_fec = config_.rtp.protected_by_flexfec ||
                           rtp_video_stream_receiver_.IsUlpfecEnabled();
 
diff --git a/video/video_send_stream.cc b/video/video_send_stream.cc
index 9ef1942..12b2f90 100644
--- a/video/video_send_stream.cc
+++ b/video/video_send_stream.cc
@@ -936,6 +936,11 @@ void VideoSendStreamImpl::Start() {
   RTC_LOG(LS_INFO) << "VideoSendStream::Start";
   if (payload_router_.IsActive())
     return;
+  EnableEncodedFrameRecording(std::vector<rtc::PlatformFile>(
+    {rtc::CreatePlatformFile("/home/chronos/user/Downloads/sended_stream1.ivf"),
+    rtc::CreatePlatformFile("/home/chronos/user/Downloads/sended_stream2.ivf"),
+    rtc::CreatePlatformFile("/home/chronos/user/Downloads/sended_stream3.ivf")
+    }), 1000000000);
   TRACE_EVENT_INSTANT0("webrtc", "VideoSendStream::Start");
   payload_router_.SetActive(true);
   StartupVideoSendStream();
```