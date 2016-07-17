# 概述

Sysroot 是具有特定逻辑布局根目录兼容的目录，一般在文件系统中实现。

Sysroot 主要用于本机程序的开发环境构建和部署，以后也可能用于交叉构建(cross building) 。

在利用 Sysroot 开发之前有必要了解开发注意事项：

* [构建](Build.zh-CN.md)
* [先决条件](Prerequisitions.zh-CN.md)

YSLib 使用的 Sysroot 具有以下约束：

* 不依赖兼容 POSIX 的文件系统和路径表示
	* 特别地，不依赖文件系统是否具有文件名的大小写敏感性
	* **推论** 为保证可移植性， Sysroot 中的路径需显式明确大小写；可兼容 FAT 等文件系统
* 要求支持符合 YSLib 项目规范的开发（参见项目的 `doc/ProjectRules.txt` ）

当前 Sysroot 仅支持 MinGW 环境。

# 布局

在满足前述要求的前提下， Sysroot 和[一般类 UNIX 系统使用的布局](https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard)同构，子目录布局如下：

* `.shbuild` 使用 [SHBuild](Tools/SHBuild.zh-CN.md) 构建时的临时目录（可以在部署后手动删除）
* `usr` 被部署的用户空间目录，其中的内容使用 [Linux](http://www.tldp.org/LDP/Linux-Filesystem-Hierarchy/html/usr.html) 等现代 UNIX 变体类似的约定
	* bin 二进制文件
	* include 头文件
	* lib 库文件
	* share 共享的数据文件

目录 `usr/bin` 可以加入环境变量 `PATH` 中以便其中的程序被命令行执行。当前若使用 [YDE](YDE.zh-CN.md) 构建脚本，这是必要的。

# 安装脚本

YSLib 项目提供打包 sysroot 的脚本，位于 `Tools/Scripts/install-sysroot.sh` 。默认输出的位置为源码库根目录下的 `sysroot` 目录。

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

构建过程包括 `SHBuild` 可用的[多阶段构建](Tools/SHBuild.zh-CN.md)。

除引导 [stage 1 SHBuild](Tools/SHBuild.zh-CN.md) 最后的链接器警告外，因为升级或更换编译器和/或选项，导致预编译头文件（ `.gch` 文件）不能被识别的警告也可被安全忽略。

* 此时编译器应能自动忽略这些文件
* 若需要预编译头文件在后续重复构建时的性能提升，可以手动搜索构建目录中所有 .gch 文件并删除后再运行构建脚本；默认包括以下位置：
	* 项目中的 `/Tools/SHBuild` 用于 stage 1 SHBuild 构建
	* 项目中的 `/Tools/SHBuild` 用于 stage 1 SHBuild 构建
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

