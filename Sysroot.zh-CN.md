# 概述

Sysroot 是布局和 POSIX 系统的根目录兼容的目录。

Sysroot 主要用于本机程序的开发环境构建和部署。在此之前有必要了解开发注意事项：

* [构建](Build.zh-CN.md)
* [先决条件](Prerequisitions.zh-CN.md)

当前 sysroot 仅支持 MinGW 环境。

# 安装脚本

YSLib 项目提供打包 sysroot 的脚本，位于 `Tools/Scripts/install-sysroot.sh` 。默认输出的位置位于源码库根目录下的 `sysroot` 目录，其中的子目录布局如下：

* .shbuild 使用 [SHBuild](Tools/SHBuild.zh-CN.md) 构建时的临时目录
* usr 被部署的用户空间目录，其中的内容使用 [Linux](http://www.tldp.org/LDP/Linux-Filesystem-Hierarchy/html/usr.html) 等现代 UNIX 变体类似的约定
	* bin 二进制文件
	* include 头文件
	* lib 库文件
	* share 共享的数据文件

临时目录可以在部署后手动删除。

目录 `usr/bin` 可以加入环境变量 `PATH` 中以便其中的程序被命令行执行。当前若使用 [YDE](YDE.zh-CN.md) 构建脚本，这是必要的。

关于脚本的其它行为，参见[脚本](Tools/Scripts.zh-CN.md)的有关说明。

# MinGW sysroot 开发指令

## 基础环境

使用 [SHBuild](Tools/SHBuild.zh-CN.md) 构建和部署运行环境，包括库和工具。

**建议阅读以下关于选项以及[脚本](Tools/Scripts.zh-CN.md)说明后再运行命令。**

可进入 `bash` 运行以下 GNU bash 脚本：
```
Tools/install-sysroot.sh
```
直接构建和部署基础环境。

**注意** 当前构建脚本使用 `uname` 判断目标的体系结构。对于 MSYS2 等环境，结果为基本系统的体系结构而不一定和目标系统相同。若使用 64 位基本系统构建 32 位目标，使用以下命令代替：
```
SHBuild_Env_Arch=i686 Tools/install-sysroot.sh
```

构建过程中的部分警告可以被安全地忽略：
* 构建 [stage1 SHBuild](Tools/SHBuild.zh-CN.md) 最后的链接器警告
* 因为升级或更换编译器和/或选项，导致预编译头文件（ .gch 文件）不能被识别，此时编译器应能自动忽略这些文件
	* 若需要预编译头文件在后续重复构建时的性能提升，可以手动搜索构建目录中所有 .gch 文件并删除后再运行构建脚本；默认包括以下位置：
		* 版本库下的 `/Tools/SHBuild` 用于 stage1 SHBuild 构建
		* 版本库下的 `/build` 构建目录
		* 安装 stage 1 SHBuild 后默认在部署的 `/sysroot/.shbuild` 继续构建目录
	* 若不需要使用预编译头文件，可参考[脚本](Tools/Scripts.zh-CN.md)说明设置变量
	* 若仅需避免产生警告，确保编译器命令行使用恰当选项，如添加 `-Wno-invalid-pch`

## 应用程序构建脚本

参见[脚本](Tools/Scripts.zh-CN.md)的对应章节。

[YSTest](ProjectDependencies.zh-CN.md) 支持使用脚本 `YSTest/SHBuild-YSTest.sh` 构建（需要指定 `PATH` ），可作为例子参考。

## 部署

当前不提供直接部署程序。构建得到的目标程序没有预设特定的位置限制，可按需转移。

确保程序能找到二进制依赖项：

* 确保[先决条件](Prerequisition.zh-CN.md)中的依赖项可以在 `PATH` 环境变量的目录被找到，或者复制到程序所在的目录。
* 对于静态链接 YFramework 和 YBase 程序，不需要其它二进制程序文件的部署。
* 使用 DLL 的程序可能依赖 YFramework.dll 和 YBase.dll ，或者 debug 配置的 YFrameworkd.dll 和 YBased.dll 。这些库已经在 sysroot 的 `bin` 目录下安装，因此可以直接把 `bin` 目录加入 `PATH` 环境变量，而不必复制或移动库文件。

参照[运行](Run.zh-CN.md)调整运行时的配置。

