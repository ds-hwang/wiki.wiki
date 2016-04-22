# Video converting
* `avconv -i foo.mkv -strict experimental -y foo.mp4`

# Memory measure
* `smem`

## Android
* `adb shell dumpsys meminfo`

## C/C++ code prettier
```
/usr/lib/llvm-3.7/bin/clang-format -style=file -i <file>
```