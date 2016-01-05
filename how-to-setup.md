如何编译 ZBar for Android
==============
首先将 zbar 代码clone到本地:

    $ git clone https://github.com/mlufei/ZBar

然后进入到 android/jni 目录下，下载最新的 libiconv 并解压：

    $ cd android/jni
    $ wget http://ftp.gnu.org/pub/gnu/libiconv/libiconv-1.14.tar.gz
    $ tar xf libiconv-1.14.tar.gz

然后进入到 libiconv 目录里先编译一下

    $ cd libiconv-1.14
    $ ./autogen.sh
    $ ./configure
    $ make

然后退出到 jni 目录下，执行 ndk-build ICONV_SRC=libiconv-1.14 进行编译

【问题 1】 libiconv 编译错误

【解决方法】 参见 how to build libiconv for android

【问题 2】 zbarjni.c:25:18: fatal error: zbar.h

【解决方法】

     修改 Android.mk 文件中 zbarjni.c 的头文件包含的位置