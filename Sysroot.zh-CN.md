# 概述

　　Sysroot 是具有特定逻辑布局根目录兼容的目录，一般在文件系统中实现。

　　Sysroot 主要用于本机程序的开发环境构建和部署，以后也可能用于交叉构建(cross building) 。

　　在利用 Sysroot 开发之前有必要了解开发注意事项：

* [构建](Build.zh-CN.md)
* [先决条件](Prerequisitions.zh-CN.md)

　　Sysroot 使用的文件系统路径满足[运行](Run.zh-CN.md)环境对外部文件的路径的约定。

　　当前 Sysroot 仅支持 MinGW 和 Linux 环境。

# 布局

　　在满足前述要求的前提下， Sysroot 部署实例使用的文件系统布局原则上和[一般类 UNIX 系统使用的布局](https://zh.wikipedia.org/zh-cn/%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F%E5%B1%82%E6%AC%A1%E7%BB%93%E6%9E%84%E6%A0%87%E5%87%86)同构，具体子目录布局如下：

* `.shbuild` ：使用 [SHBuild](Tools/SHBuild.zh-CN.md) 构建时的临时目录（可以在部署后手动删除）。
* [系统前缀字符串](Tools/Scripts.zh-CN.md)指定的作为[安装路径前缀](Tools/Scripts.zh-CN.md)的最后一个路径组件的目录文件名（如 `usr` ）：被部署的用户空间目录，其中的内容使用 [Linux](http://www.tldp.org/LDP/Linux-Filesystem-Hierarchy/html/usr.html) 等现代 UNIX 变体类似的约定：
	* `bin` ：二进制文件。
	* `include` ：头文件。
	* `lib` ：库文件。
	* `share` ：共享的数据文件。
		* `share/NPLA1` ：NPLA1 脚本部署位置。
	* `var` ：程序运行时可修改的数据。

　　其中，除 `var` 外，这些目录中的内容在安装或维护部署情形外通常应保持只读。

　　对 MinGW32 和 MinGW64 平台，系统前缀字符串指定的路径和 MSYS2 构建系统的 `/etc/msystem` 脚本指定的 `MSYSTEM_PREFIX` 的值一致，对应 [MSYS2 支持的两个 `mingw` 子系统路径](https://github.com/msys2/msys2/wiki/MSYS2-introduction#file-system)。

　　上述 `bin` 目录可以加入环境变量 `PATH` 中以便其中的程序被命令行执行。当前若使用 [YDE](YDE.zh-CN.md) 构建脚本，这是必要的。

# 安装脚本

　　YSLib 项目提供打包 Sysroot 的脚本，位于 `Tools/Scripts/install-sysroot.sh` 。默认输出的位置为版本库根目录下的 `sysroot` 目录。

　　关于本章讨论以外的脚本的其它行为，参见[脚本](Tools/Scripts.zh-CN.md)的有关说明。

## NPLA1 脚本部署

　　安装脚本在 [stage 2 SHBuild](Tools/SHBuild.zh-CN.md) 构建和安装后，安装（复制）版本库中的以下位置的脚本文件（无视路径前缀）到安装路径下的 `share/NPLA1` ：

* `Tools/Script/SHBuild-BuildApp.txt`
* `Tools/Script/SHBuild-YSLib-common.txt`

# Sysroot 开发指令

## 基础环境

　　使用 [SHBuild](Tools/SHBuild.zh-CN.md) 构建和部署运行环境，包括库和工具。

**建议阅读以下关于选项以及[脚本](Tools/Scripts.zh-CN.md)说明后再运行命令。**

　　可进入 `bash` 运行以下 GNU bash 脚本：

```
Tools/install-sysroot.sh
```

　　直接构建和部署基础环境。

**注意** 当前构建脚本默认使用 `uname` 判断目标的体系结构。对于 MSYS2 等环境，结果为基本系统的体系结构而不一定和目标系统相同。若使用 64 位基本系统构建 32 位目标，使用以下命令代替：

```
SHBuild_Env_Arch=i686 Tools/install-sysroot.sh
```

　　此处[自动环境检测](Prerequisitions.zh-CN.md)的机制同 shell 脚本 `Tools/Scripts/SHBuild-common.sh` 中的函数 `SHBuild_CheckUName` ，详见[脚本](Tools/Scripts.zh-CN.md)的说明。

　　构建过程包括 `SHBuild` 可用的[多阶段构建](Tools/SHBuild.zh-CN.md)。

除引导 [stage 1 SHBuild](Tools/SHBuild.zh-CN.md) 最后的链接器警告外，因为升级或更换编译器和/或选项，导致预编译头文件（ `.gch` 文件）不能被识别的警告也可被安全忽略。

* 此时编译器应能自动忽略这些文件
* 若需要预编译头文件在后续重复构建时的性能提升，可以清理这些文件，一般在对应项目生成的相同目录；可手动搜索构建目录中所有 `.gch` 文件并删除后再运行构建脚本，默认包括以下位置：
	* 项目中的 `/Tools/SHBuild` 用于 stage 1 SHBuild 构建
	* 项目中的 `/build` 构建目录
	* 安装 stage 1 SHBuild 后默认在部署的 `/sysroot/.shbuild` 继续构建目录
* 若不需要使用预编译头文件，可参考[脚本](Tools/Scripts.zh-CN.md)说明设置变量
* 若仅需避免产生警告，确保编译器命令行使用恰当选项，如添加 `-Wno-invalid-pch`

**注意** 预编译头文件不保证对不同的 Windows 系统版本兼容，参见[先决条件](Prerequisitions.zh-CN.md)中 PC(Win32) 平台关于操作系统版本的说明。

## 应用程序构建脚本

　　参见[脚本](Tools/Scripts.zh-CN.md)的对应章节。

[YSTest](ProjectDependencies.zh-CN.md) 支持使用脚本 `/YSTest/SHBuild-YSTest.sh` 构建（需要指定 `PATH` ），可作为例子参考。

　　脚本依赖已构建的 stage 2 基础环境（构建脚本和库文件等），但和其它 stage 2 应用不同，当前默认情况下使用 `build` 目录下的平台目录存放生成的文件（中间文件和生成的可执行程序示例）。

## 部署

　　除安装脚本外，当前不提供直接部署程序。

　　参照[运行](Run.zh-CN.md)确定二进制依赖项位置和调整运行时的配置。

