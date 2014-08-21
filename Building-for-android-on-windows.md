Ensure you have cygwin installed with "cpio" module

Ensure you have CMake 2.8.11+ installed (use the windows binary!)

Download and install the android SDK and platform tools
Download and extract the android NDK (r8e is the latest supported version http://dl.google.com/android/ndk/android-ndk-r8e-windows-x86_64.zip )

For luajit you will also need mingw installed (the windows version not the cygwin one!) http://tdm-gcc.tdragon.net/download get the TDM64 edition (don't worry it has 32bit support built in too!) and add it to your path

you can edit the bin/build-android.sh file to disable the modules you don't want

Then From cygwin:
```
export ANDROID_NDK=c:/Users/David/AppData/Local/moaicli/deps/android-ndk/android-ndk-r8e
```
note that the path to your ndk has forward slashes but not the normal /cygdrive/c stuff at the front!

then from moai-dev folder
```
./bin/build-android.sh --windows
```

NB A contributor has a tool called moaicli http://halfnelson.github.io/moaicli/ which can do all this for you (including checking out this sdk)