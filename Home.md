https://blog.seeflower.dev/archives/16/
https://bbs.pediy.com/thread-265418.htm


sudo apt-get install texinfo

sudo apt-get install build-essential curl git lib32stdc++-9-dev libc6-dev-i386 nodejs npm python3-dev python3-pip

sudo apt-get install gcc-multilib g++-multilib

wget https://build.frida.re/deps/20210708/toolchain-linux-x86_64.tar.bz2
wget https://build.frida.re/deps/20210708/sdk-linux-x86_64.tar.bz2
wget https://build.frida.re/deps/20210708/sdk-android-arm.tar.bz2
wget https://build.frida.re/deps/20210708/sdk-android-arm64.tar.bz2

https://dl.google.com/android/repository/android-ndk-r22-linux-x86_64.zip

export ANDROID_NDK_ROOT=/home/fang/frida-build/android-ndk-r22
export PATH=$ANDROID_NDK_ROOT:$PATH

make -f Makefile.toolchain.mk

sudo apt-get install flex bison
sudo apt-get install gawk

sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.8 1



git clone --recurse-submodules https://github.com/frida/frida.git
 
 
git clone -b 14.2.18  https://github.com/frida/frida.git
git submodule update --init --recursive



git clone --branch 14.2.18 https://github.com/frida/frida.git

releng/generate-version-header.py  报错没有版本头文件

releng/setup-env.sh 下载官方编译好的工具链 和 sdk

patch：
linux-host-session.vala      new AgentDescriptor (PathTemplate ("frida-agent-<arch>.so"),

frida-helper-process.vala    new TemporaryFile.from_stream ("frida-helper-32",
frida-helper-process.vala    new TemporaryFile.from_stream ("frida-helper-64",