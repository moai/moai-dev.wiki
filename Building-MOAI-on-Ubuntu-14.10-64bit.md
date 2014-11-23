Tested on fresh ubuntu 14.10 box at Digital Ocean

```bash
apt-get install cmake git-core build-essential
apt-get install libglu1-mesa-dev libxmu-dev libxi-dev
apt-get install libxxf86vm-dev

git clone https://github.com/moai/moai-dev

cd moai-dev
git checkout 1.5-stable

./bin/build-linux-sdl.sh
```