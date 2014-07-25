# 开发说明 #

当前没有面向最终用户的说明。以下为面向开发者的说明。

# 先决条件 #

特定历史版本依赖的环境/平台库版本见文档。

## PC/DS(DS) ##

* ARM 目标平台 C/C++ 交叉编译环境
* GNU make 3.78 或以上版本
* DeSmuME 0.9.9 **（注意新版本因为存在 bug 暂时不支持运行自制程序。）**

建议使用发布时最新版本的 [devkitPro](http://devkitpro.org/) 。

## PC(MinGW32) ##

Microsoft Windows XP 或以上版本操作系统。 MinGW 工具链，包含 G++ 4.7.2 或以上。

当前一般使用 [MinGW-W64](http://mingw-w64.sourceforge.net/) 发行版，如 [mingw-builds](http://sourceforge.net/projects/mingw-w64/files/latest/download) 。

也可以使用 [MSYS2](http://sourceforge.net/projects/msys2/files/latest/download) ，使用以下命令行安装所需工具：
```
pacman -S mingw-w64-i686-gcc mingw-w64-i686-make
```
及其它开发和定制中可能使用的可选依赖：
```
pacman -S mingw-w64-i686-gdb mingw-w64-i686-nasm mingw-w64-i686-clang mingw-w64-i686-FreeImage mingw-w64-i686-freetype
```

# 获取源代码 #

## 通过 Mercurial ##

安装 [Mercurial](http://mercurial.selenic.com/) ，使用命令行
```
hg clone https://bitbucket.org/FrankHB/yslib YSLib
```
或
```
hg clone https://yslib.googlecode.com/hg/ YSLib
```
得到源代码的本地副本。

若已有本地副本，可使用
```
hg pull -u
```
同步更新到最新版本。

或者安装客户端（如 [TortoiseHg](http://tortoisehg.bitbucket.org/) ）进行以上操作。具体使用参考软件附带的手册。

## 通过 Git ##

安装 [Git](http://git-scm.com/) ，使用以下命令行之一得到源代码的本地副本：
```
git clone https://github.com/FrankHB/YSLib.git YSLib
```
```
git clone https://gitcafe.com/FrankHB/YSLib.git YSLib
```
```
git clone http://git.oschina.net/FrankHB/yslib.git YSLib
```

若已有本地副本，可使用
```
git pull
```
同步更新到最新版本。

或者安装客户端（如 [TortoiseGit](http://tortoisegit.net/) ）进行以上操作。具体使用参考软件附带的手册。

## 下载已发布版本 ##

也可以在以下[归档](Archives.zh-CN.md)中获得特定发布版本的源代码。

# 项目依赖性 #

示例项目 YSTest 在 DS 上依赖 YSTest_ARM7 和 YSTest_ARM9 两个项目， YSTest_ARM9 依赖于 YFramework ；在 MinGW32 上直接依赖 YFramework 。

 YFramework 依赖 YBase 。

要手动增加库，把相应的 .a 文件加入相应的 lib 目录下，否则需要手动修改对应的 Makefile 。

## 生成路径 ##

设 $(Configuration) 是生成配置名称，则各个项目生成的文件在项目的 `$(Configuration)` 子目录下。

默认生成配置名称可以是 `debug` 或 `release`（注意此项的大小写会在 `Makefile` 中表现出区别）。

编译中间文件在项目的 `bulid` 子目录下。

# 构建 #

## Microsoft Visual Studio ##

源代码包含 Microsoft Visual Studio 2012/2013 解决方案 .sln 文件。可以直接生成解决方案。注意若修改被依赖项目代码后直接生成，依赖项目也不会重新编译，需要手动清除或重新编译。

当前包含了平台中立项目（便于源代码管理，不实际生成）、 DS 项目和 MinGW32 项目，但仅支持生成 DS 平台文件（需要 devkitPro 支持）。

## Code::Blocks ##

从 b217 (2011-06-13) 起支持。

源代码包含 Code::Blocks 工作空间 .workspace 文件。

当前包含了平台中立项目（项目名不含下划线，便于源代码管理，不实际生成）、 DS 项目和 MinGW32 项目，支持构建 DS 项目和 MinGW32 项目，每个分别包含 debug 和 release 配置。除此之外， MinGW32 项目还支持 debug_DLL 配置和 release_DLL 配置，用于生成动态链接库或使用动态链接库生成可执行文件。

对于 DS 可以分别编译其它各个项目，但不能运行。可以在工具菜单添加 DeSmuME 命令行运行。

## 命令行（适用于 DS 等使用 Makefile 的平台） ##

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
 
## SHBuild ##

试验支持的命令行工具，位于 `/Tools/SHBuild` ，可以用来遍历目录编译链接本机程序。

**在 `Tools/SHBuild` 目录下** 运行`build.sh` 生成 SHBuild 可执行文件，然后使用 `SHBuild-YSLib.sh` 生成本机静态库。暂时不支持动态库。

# 运行 #

## 配置文件 ##

文件 `yconf.txt` 为 YFramework 程序的公共配置。

在 MinGW 上一个正确的配置可能是这样的：
```
YFramework 
(
	DataDirectory "C:\Data\\"
)
(
	FontDirectory "C:\Windows\Font\\"
)
(
	FontFile "C:\Windows\Font\FZYTK.TTF"
)
```
这里路径分别为数据目录路径、字体文件目录路径和字体文件路径。

对于使用了编码转换的一般 GUI 程序，数据文件至少需要包括 `/Data/cp113.bin` ，否则在启动时异常退出。

后两者只要其中之一有效即可（若没有成功指定字体文件路径，则默认字体文件路径不确定。）

## DS ##

环境变量 NDSEmulator 为 DeSmuME 可执行文件的绝对路径，运行命令行类似
```
$(NDSEmulator) $(TargetPath) --cflash-path=H:\NDS\efsroot
```

这里 `H:\NDS\efsroot` 是 .nds 获取的文件系统默认目录，可以自行定义，运行时会加载其中的内容。

**注意：DeSmuME svn4030 及之后版本会在载入 MPCF 映像时错误地忽略 `--cflash-path` 选项，以 仿真 → GBA 插槽 菜单中的设置指定正确的路径。**

