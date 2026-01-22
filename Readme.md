This repo describes how to build android emulator for arm64 linux machine.
The release is built from a local machine because standard github runner doesn't have enough storage.

## Build Emulator on x86_64 host machine

[out of date reference](https://developer.android.com/studio/releases/emulator#emulator_for_arm64_hosts)

```shell
mkdir emu
cd emu
repo init -u https://android.googlesource.com/platform/manifest -b emu-master-dev --depth=1
repo sync -qcj 12
python -m venv venv
source venv/bin/activate
cd external/qemu
pip install absl-py urlfetch
sudo apt-get install crossbuild-essential-arm64
python android/build/python/cmake.py --target linux_aarch64 --task distribution --dist ../../dist
```

The emulator zip can be found under ../../dist

Advanced options

```
--task-disable clean - Skip cleaning (faster rebuilds)
--config debug - Build debug instead of release
--out <path> - Custom output directory
--ccache auto - Enable compiler cache
```

Patches
A small missing include bug leads to build failed on Ubuntu 24.04, can be fix by following patch

```
diff --git a/android/android-emu/android/snapshot/Snapshotter.cpp b/android/android-emu/android/snapshot/Snapshotter.cpp
index 2b607f59..a1ac4c48 100644
--- a/android/android-emu/android/snapshot/Snapshotter.cpp
+++ b/android/android-emu/android/snapshot/Snapshotter.cpp
@@ -51,8 +51,10 @@
 #include "android/utils/system.h"

 #include <cassert>
+#include <chrono>
 #include <fstream>
 #include <string_view>
+#include <thread>
 #include <utility>

 #ifdef __x86_64__
```
