# 先决条件 #

特定历史版本依赖的环境/平台库版本见文档。

当前支持 GNU C++ 编译器 4.8 或以上版本（仅测试 4.8.2 和 4.9.1 ）。

## PC/DS(DS) ##

* ARM 目标平台 C/C++ 交叉编译环境
* GNU make 3.78 或以上版本
* DeSmuME 0.9.9 **（注意新版本因为存在 bug 暂时不支持运行自制程序。）**

建议使用发布时最新版本的 [devkitPro](http://devkitpro.org/) 。

## PC(MinGW32) ##

Microsoft Windows XP 或以上版本操作系统。 32 位(i686) MinGW 工具链（当前仅测试 MinGW-W64 ，历史版本曾经测试 MinGW.org 可用）。 64 位工具链在部分版本测试可用，但未正式支持。

建议使用 [MSYS2](http://sourceforge.net/projects/msys2/files/latest/download) ，设置 `bash` 到 `PATH` 环境变量中，进入 `bash` （此处也可以使用其它 Shell ）后运行以下 POSIX Shell 脚本安装或更新所需工具：
```
Tools/msys2-pacman-update.sh
```
若需要确认，按 `Y` 。首先安装必要的工具，其次安装可选（但推荐）的工具。

也可使用 [MinGW-W64](http://mingw-w64.sourceforge.net/) 发行版，如 [mingw-builds](http://sourceforge.net/projects/mingw-w64/files/latest/download) ，并自行获得和配置以上工具。

**注意** [GCC 4.9 起使用链接时优化(LTO) 默认不启用 -ffat-lto-objects 选项](http://gcc.gnu.org/gcc-4.9/changes.html)，因此需要链接器具有 LTO 插件支持，否则在启用 `-flto` 选项时会出现无法解析符号的链接错误。

MSYS2 的 binutils-git 包的 `gnu-ar` 启用了 LTO 插件，可以直接使用。

