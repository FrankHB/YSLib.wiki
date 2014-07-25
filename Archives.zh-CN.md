# 概要 #

归档文件目前存放于百度云网盘中。

因为分享限制，地址可能需要更新。

# 命名规约 #

文件名使用 [体系结构名-]包名-版本[-配置].后缀 。“[]”中为可选项。

对于二进制文件和库文件，体系结构名使用目标三元组(target triplet)分类：platform-OS-toolchain ；不限定体系结构的使用 "any" 。

# 归档 #

## 二进制文件 ##

说明：

 .nds 可以直接在 DeSmuMe 中运行，但需要指定 MPCF 路径。

 .exe 依赖于下述 lib 类型和 [mingw-builds](http://sourceforge.net/projects/mingwbuilds) 中的运行时动态库文件(libgcc-sjlj/libstdc++/libwinpthread) 。

下载：

 http://pan.baidu.com/s/1mgjxaY0#dir/path=%2FShared%2FYSLib%2Fbin


依赖项下载：

 build 400 依赖的镜像可在：http://pan.baidu.com/share/link?shareid=190095&uk=3808735454#dir/path=%2FShared%2Fsf.net%2Fmingwbuilds 下载 x32-4.8.0-release-posix-sjlj-rev0.7z 。

## 文档 ##

 Doxygen 生成的 HTML 文档。

下载：

 http://pan.baidu.com/s/1mgjxaY0#dir/path=%2FShared%2FYSLib%2Fdoc

## 库文件 ##

 /any 包含平台无关的文件，即头文件和运行时需要加载的数据文件。

其它目录中为已编译的库文件。

下载：

 http://pan.baidu.com/s/1mgjxaY0#dir/path=%2FShared%2FYSLib%2Flib

## 源代码包 ##

已经打包好的源代码。

下载：

 http://pan.baidu.com/s/1mgjxaY0#dir/path=%2FShared%2FYSLib%2Fsrc

