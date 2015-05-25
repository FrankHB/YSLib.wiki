# 概要

归档文件目前存放于百度云网盘中。

因为分享限制，地址可能需要更新。

# 命名规约

文件名使用 [体系结构名-]包名-版本[-配置].后缀 。“[]”中为可选项。特定平台的目录名可参照此规约。

对于二进制文件和库文件，体系结构名使用目标三元组(target triplet)分类：platform-OS-toolchain ；不限定体系结构的使用 "any" 。

# 归档

## 二进制文件

运行时依赖参见[运行说明](Run.zh-CN.md)。

### 下载

http://pan.baidu.com/s/1mgjxaY0#dir/path=%2FShared%2FYSLib%2Fbin

### [Sysroot](Sysroot.zh-CN.md)

b600 起提供在 release 配置下构建部署的 MinGW Sysroot 。

因为归档文件限制，符号链接压缩为空文件。如需使用符号链接位置的库，可以手动恢复，流程参见[构建脚本](Tools/Scripts.zh-CN.md)。

### [YDE](YDE.zh-CN.md)

b600 起提供 release 配置下在 Sysroot 上构建的 YDE 。

其中的可执行文件依赖 YBase 和 YFramework 动态库。

### 依赖项下载

build 400 依赖的镜像可在：http://pan.baidu.com/share/link?shareid=190095&uk=3808735454#dir/path=%2FShared%2Fsf.net%2Fmingwbuilds 下载 x32-4.8.0-release-posix-sjlj-rev0.7z 。
 
build 600 起[版本库中不再保持二进制文件](Development.zh-CN.md)。源码包 `src-*.7z` 中包括已经编译的外部依赖项。此外，各个平台目录下的 `External-*.7z` 单独对依赖项打包，可参照前文中的位置自行放置。

## 文档

 Doxygen 生成的 HTML 文档。

下载：

 http://pan.baidu.com/s/1mgjxaY0#dir/path=%2FShared%2FYSLib%2Fdoc

## 库文件

 /any 包含平台无关的文件，即头文件和运行时需要加载的数据文件。

其它目录中为已编译的库文件。

下载：

 http://pan.baidu.com/s/1mgjxaY0#dir/path=%2FShared%2FYSLib%2Flib

## 源代码包

已经打包好的源代码。

下载：

 http://pan.baidu.com/s/1mgjxaY0#dir/path=%2FShared%2FYSLib%2Fsrc

