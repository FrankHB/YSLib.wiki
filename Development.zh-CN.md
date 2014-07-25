# 开发说明 #

当前没有面向最终用户的说明。以下为面向开发者的说明。

# 先决条件 #

特定历史版本依赖的环境/平台库版本见文档。

## PC/DS(DS) ##

* ARM 目标平台 C/C++ 交叉编译环境
* GNU make 3.78 或以上版本
* DeSmuME（尽可能使用 SVN 最新版本，注意2010年的正式版仍然有 libnds 兼容性等问题； 2012-01-01 注：svn4030 开始的版本因为 MPCF 忽略 --cflash-path 的 bug 无法通过命令行读文件）

建议使用发布时最新版本的 [devkitPro](http://devkitpro.org/) 。

## PC(MinGW32) ##

Microsoft Windows XP 或以上版本操作系统。 MinGW 工具链，包含 G++ 4.7.2 或以上。 

# 获取源代码 #

安装 [Mercurial](http://mercurial.selenic.com/) ，使用命令行
```
hg clone https://bitbucket.org/FrankHB/yslib yslib
```
或
```
hg clone https://yslib.googlecode.com/hg/ yslib
```
得到源代码的本地副本。

或者安装客户端（如 [TortoiseHg](http://tortoisehg.bitbucket.org/) ）得到源代码的副本。

具体使用参考软件附带的手册。

也可以在以下[归档](Archives.zh-CN.md)中获得特定发布版本的源代码。

# 项目依赖性 #

示例项目 YSTest 在 DS 上依赖 YSTest_ARM7 和 YSTest_ARM9 两个项目， YSTest_ARM9 依赖于 YFramework ；在 MinGW32 上直接依赖 YFramework 。

 YFramework 依赖 YBase 。

要手动增加库，把相应的 .a 文件加入相应的 lib 目录下，否则需要手动修改对应的 Makefile 。

## 生成路径 ##

设 $(Configuration) 是生成配置名称，则各个项目生成的文件在项目的 $(Configuration) 子目录下。

默认生成配置名称可以是 debug 或 release（注意此项的大小写会在 Makefile 中表现出区别）。

编译中间文件在项目的 bulid 子目录下。

# 构建 #

## Microsoft Visual Studio ##

源代码包含 Microsoft Visual Studio 2012/2013 解决方案 .sln 文件。可以直接生成解决方案。注意若修改被依赖项目代码后直接生成，依赖项目也不会重新编译，需要手动清除或重新编译。

当前包含了平台中立项目（便于源代码管理，不实际生成）、 DS 项目和 MinGW32 项目，但仅支持生成 DS 平台文件（需要 devkitPro 支持）。

## Code::Blocks ##

从 b217 (2011-06-13) 起支持。

源代码包含 Code::Blocks 工作空间 .workspace 文件。

当前包含了平台中立项目（项目名不含下划线，便于源代码管理，不实际生成）、 DS 项目和 MinGW32 项目，支持构建 DS 项目和 MinGW32 项目，每个分别包含 debug 和 release 配置。除此之外， MinGW32 项目还支持 debug_DLL 配置和 release_DLL 配置，用于生成动态链接库或使用动态链接库生成可执行文件。

对于 DS 可以分别编译其它各个项目，但不能运行。可以在工具菜单添加 DeSmuME 命令行运行。

## 命令行 ##

设 $(Configuration) 是生成配置名称，则

在各个项目目录下运行
```
make -r BUILD=$(Configuration) 2>&1 | sed -e %27s/\(.[a-zA-Z]\+\):\([0-9]\+\):/\1(\2):/%27
```
即可生成。

在各个项目目录下运行
```
make -r BUILD=$(Configuration) rebuild 2>&1 | sed -e %27s/\(.[a-zA-Z]\+\):\([0-9]\+\):/\1(\2):/%27
```
即可重新生成。

在各个项目目录下运行
```
make -r BUILD=$(Configuration) clean
```
即可清除生成。

对于 DS 项目，注意项目依赖性以确定生成顺序：

 YSLib 依赖于 YCLib ；

 YSTest_ARM9 依赖于 YSLib ；

 YSTest 依赖于 YSTest_ARM7 和 YSTest_ARM9 。

# 运行 #

环境变量 NDSEmulator 为 DeSmuME 可执行文件的绝对路径，运行命令行类似
```
$(NDSEmulator) $(TargetPath) --cflash-path=H:\NDS\efsroot
```

这里 `H:\NDS\efsroot` 是 .nds 获取的文件系统默认目录，可以自行定义，运行时会加载其中的内容。

**注意：DeSmuME svn4030 及之后版本会在载入 MPCF 映像时错误地忽略 --cflash-path 选项，以 仿真 → GBA 插槽 菜单中的设置指定正确的路径。**

