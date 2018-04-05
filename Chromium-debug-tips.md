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

# thirdparty
## WebRTC
* capture ivf file
```
+++ b/video/video_receive_stream.cc
@@ -176,6 +176,7 @@ void VideoReceiveStream::Start() {
   if (decode_thread_.IsRunning())
     return;
 
+  EnableEncodedFrameRecording("foo.txt", 1000000000);
   bool protected_by_fec = config_.rtp.protected_by_flexfec ||
                           rtp_video_stream_receiver_.IsUlpfecEnabled();

```