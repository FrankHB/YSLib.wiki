# 先决条件

特定历史版本依赖的详细环境和平台库版本参见开发文档 `doc/Dependencies.txt` 。以下仅为当前最新主分支版本的概要。

除非另行约定，支持的 C++ 实现为 GNU C++ 4.9 或以上版本。

## PC/DS(DS)

支持的构建环境：

* ARM 目标平台 C/C++ 交叉编译环境和 GNU make 3.78 或以上版本以及生成 .nds 的 ndstool 工具
	* 发布和一般提交时仅测试 devkitPro 最新版本，目标平台三元组 arm-none-eabi

支持的运行环境：

* Nintendo/iQue DS[Lite/i/LL]
	* 仅测试了 iQue DS Lite
* DeSmuME 0.9.9 **（注意新版本因为存在 bug 暂时不支持运行自制程序。）**

建议使用发布时最新版本的 [devkitPro](http://devkitpro.org/) 。

## PC(MinGW32)

支持的构建环境：

* 目标 32 位(i686) MinGW GCC 工具链
	* 支持 MinGW-W64 （目标三元组 i686-w64-mingw32 ）和 MinGW.org （目标平台三元组 i686-pc-mingw32 ），但一般提交时仅测试前者
	* 仅测试 Windows 上的本机构建（构建平台三元组同目标平台三元组）

非正式支持的构建环境：

* 目标 64 位(x86_64) MinGW GCC 工具链（目标平台三元组 x86_64-w64-mingw32 或 x86_64-pc-mingw32 ）
* 以上工具链中使用 LLVM-Clang++ 代替 GCC

支持的运行环境：

* Microsoft Windows XP 或以上版本操作系统
	* 对于 64 位目标工具链构建的程序，需要 64 位操作系统
* 构建环境匹配的附加运行库，默认支持的工具链包括：
	* libwinpthread-1.dll
	* libgcc_s_dw2-1.dll
	* libstdc++-6.dll

建议使用 [MSYS2](http://sourceforge.net/projects/msys2/files/latest/download) ，设置 `bash` 到 `PATH` 环境变量中，进入 `bash` （此处也可以使用其它 Shell ）后运行以下 POSIX Shell 脚本安装或更新所需工具：
```
Tools/msys2-pacman-update.sh
```
若需要确认，按 `Y` 。首先安装必要的工具，其次安装可选（但推荐）的工具。

也可使用 [MinGW-W64](http://mingw-w64.sourceforge.net/) 发行版，如 [mingw-builds](http://sourceforge.net/projects/mingw-w64/files/latest/download) ，并自行获得和配置以上工具。

**注意** [GCC 4.9 起使用链接时优化(LTO) 默认不启用 -ffat-lto-objects 选项](http://gcc.gnu.org/gcc-4.9/changes.html)，因此需要链接器具有 LTO 插件支持，否则在启用 `-flto` 选项时会出现无法解析符号的链接错误。

MSYS2 的 binutils-git 包的 `gnu-ar` 启用了 LTO 插件，可以直接使用。

### Windows 子系统(subsystem)

[Windows NT 内核以上支持不同的称为*子系统* 的用户模式运行时环境](http://zh.wikipedia.org/wiki/Windows_NT%E4%BD%93%E7%B3%BB%E7%BB%93%E6%9E%84) ，主要包括 Win32 子系统、 OS/2 子系统和 POSIX 子系统。

因为标准库实现以及 YFramework 的部分组件依赖 Win32 API ， YSLib 在 Windows 上的实现依赖只在 Win32 子系统。

Microsoft Visual C++ 提供 [`/SUBSYSTEM` 链接器选项](http://msdn.microsoft.com/zh-cn/library/fcc1zstk.aspx)来指定不同的子系统。在此 `CONSOLE` 指定控制台程序，而 `WINDOWS` 指定非控制台的通常使用 GUI 的程序，它们都使用 Win32 子系统实现。两者的入口不同。

在 MinGW 工具链的命令行中，选项 `-mconsole` 和 `-mwindows` 对应以上选项。若没有指定，一般默认为前者。通常 `-mwindows` 隐式使用一些附加的库，如 `-lgdi32 -lcomdlg32` 。和 VC++ 不同，当前使用的 MinGW 实现一般可以支持统一使用 `main` 作为入口，不需要特别修改。

对 `gcc` 或 `g++` ，使用 `-dumpspecs` 查看内建支持的 specs 。 Clang/Clang++ 不适用 specs ，需要查看文档和源码。

