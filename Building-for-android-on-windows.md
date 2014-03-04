Ensure you have cygwin installed with "cpio" module

From cygwin:
```
export ANDROID_NDK=c:/Users/David/AppData/Local/moaicli/deps/android-ndk/android-ndk-r8e
```
note that the path to your ndk has forward slashes but not the normal /cygdrive/c stuff at the front!

then from moai-dev folder
```
./bin/build-android.sh --windows
```
