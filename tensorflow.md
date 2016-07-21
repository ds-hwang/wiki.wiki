# Build

* Check [Setting up TensorFlow for Development](https://www.tensorflow.org/versions/r0.9/get_started/os_setup.html)
```
# build with android demo
bazel build -c opt //tensorflow/tools/pip_package:build_pip_package //tensorflow/examples/android:tensorflow_demo --verbose_failures
```