# Bagic
* [hardware info](http://www.binarytides.com/linux-commands-hardware-info/)
![](https://chrome.google.com/webstore/detail/gmknccjepdifpfalllpcffbmcpchhjln)
[asd](https://www.youtube.com/watch?v=YQmTAasQqys)
## Memory measure
* `smem`

### Android
* `adb shell dumpsys meminfo`

# Video converting
* `avconv -i foo.mkv -strict experimental -y foo.mp4`

## Gopro timelapse
```
ffmpeg -framerate 20 -pattern_type glob -i "G001*.JPG" -c:v libx264 -pix_fmt yuv420p -movflags +faststart output.mp4
```
* more about [ffmpeg options](http://www.smorgasbork.com/2009/09/14/ffmpeg-the-mother-of-all-command-lines/)

## mp4 merge
```
MP4Box -cat file1.mp4 -cat file2.mp4 -new mergedFile.mp4
```

## query video devices
```
v4l2-ctl --list-formats-ext -d 1
```

## Video frame buffer generate for test
```
Generate a stream of 100 frames with every 10th frame as a key-frame(I-frame)
gst-launch-1.0  -v videotestsrc pattern=ball num-buffers=100 ! vaapivp8enc keyframe-period=10 ! matroskamux ! filesink location=sample_320x240_vp8_10thI.webm

Generate a vp8 frames (with every frame as ivf) : https://wiki.multimedia.cx/index.php/IVF
gst-launch-1.0 -v filesrc location=sample_320x240_vp8_10thI.webm ! matroskademux ! avmux_ivf ! multifilesink location=vp8_%d.vp88 

Decode and play the generated vp8 frames using hardware decoder and software renderer
gst-launch-1.0 multifilesrc location=vp8_%d.vp8 ! ivfparse !  vaapivp8dec ! xvimagesink


If you don't want to stuff ivf header into each frame , could be useful for debugging , but never be playable
gst-launch-1.0 -v filesrc location=sample_320x240_vp8_10thI.webm ! matroskademux !  multifilesink location=vp8_%d.vp8
```

# Network
## open a port in the firewall
```
iptables -A INPUT -p tcp --dport <port> -j ACCEPT
```

# For coding
## C/C++ code prettier
```
/usr/lib/llvm-3.7/bin/clang-format -style=file -i <file>
```

## image diff
* use [beyond compare](http://www.scootersoftware.com/download.php)

# ChromeOS
## crostini
```
vmc start dev
run_container.sh –container_name=stretch –user=<username> –shell
```

# Android
## usb permission
* [android adb devices on linux](https://android.stackexchange.com/questions/122644/getting-and-no-permissions-when-using-adb-devices-on-linux/195443#195443)
```
adb connect 10.7.201.18:5555
adb devices
adb -s 10.7.201.18:5555 root
adb devices
adb connect 10.7.201.18:5555
adb -s 10.7.201.18:5555 remount
adb -s 10.7.201.18:5555 shell
adb -s 10.7.201.18:5555 push out/x64/dm /data/local/tmp
adb -s 10.7.201.18:5555 push resources /data/local/tmp
adb -s 10.7.201.18:5555 shell "cd /data/local/tmp; ./dm --src gm --config gles"
```