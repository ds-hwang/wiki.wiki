# Bagic
* [hardware info](http://www.binarytides.com/linux-commands-hardware-info/)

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

## mp4 merge
```
MP4Box -cat file1.mp4 -cat file2.mp4 -new mergedFile.mp4
```

## query video devices
```
v4l2-ctl --list-formats-ext -d 1
```

# For coding
## C/C++ code prettier
```
/usr/lib/llvm-3.7/bin/clang-format -style=file -i <file>
```

## image diff
* use [beyond compare](http://www.scootersoftware.com/download.php)