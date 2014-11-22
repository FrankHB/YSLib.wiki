# 开发说明 #

当前没有面向最终用户的说明。

以下为面向开发者的说明。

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

# 获取源代码 #

建议通过 [Mercurial](http://mercurial.selenic.com/) 或 [Git](http://git-scm.com/) 获取仓库中的最新代码。

## 通过 Mercurial ##

安装 Mercurial ，使用命令行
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

安装 Git ，使用以下命令行之一得到源代码的本地副本：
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

注意这些代码一般比仓库中的旧。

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

试验支持的命令行工具，位于 `Tools/SHBuild` ，可以用来遍历目录编译链接本机程序。当前仅支持 MinGW32/MinGW64 环境。

直接（不带参数）运行 `SHBuild` 查询使用方法和选项等说明。

当前 SHBuild 支持的命令行直接传递给后端，若需要构建复杂项目需要脚本支持。

运行脚本 `Tools/SHBuild-build.sh` 生成 SHBuild 可执行文件，然后使用 `SHBuild-YSLib.sh` 生成本机 `release` （非调试）配置的静态库和动态库。暂时不支持其它配置。

运行脚本 `Tools/SHBuild-self-host.sh` 自举测试使用上述脚本编译得到的 `SHBuild` 。

关于使用 `bash` 构建库和测试项目以及用户程序，参见下文关于 **MinGW sysroot** 的说明。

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

在 `desmume.ini` 中有效的最小配置：
```
[GBAslot]
type=1
[GBAslot.CFlash]
fileMode=0
path=H:\NDS\efsroot\
```

## MinGW sysroot ##

### 基础环境 ###

使用 `SHBuild` 构建和部署运行环境，包括库和工具。

**建议阅读以下关于选项的说明后再运行命令。**

可进入 `bash` 运行以下 GNU bash 脚本：
```
Tools/install-sysroot.sh
```
直接构建和部署基础环境。

构建时会调用 `Tools/Scripts` 目录下的脚本，按需构建 `SHBuild` 后间接调用 `SHBuild` 构建 `YBase` 和 `YFramework` 的静态库和动态库，再构建依赖于动态库的 `SHBuild` 。

部署时会优先使用 `rsync` 更新文件和目录，调用 `cmd` 的 `mklink` 在必要时创建符号链接或硬链接；若失败则改为普通复制。仅当被部署的文件为中间目标启用硬链接，以免后续操作意外覆盖源文件。注意在 Windows 上创建符号链接可能因为权限不足失败，取决于用户和组策略。建议使用系统管理权限运行以避免可能的权限问题。

生成目录默认位于仓库副本下的 `sysroot` 。

### 基础环境构建脚本的选项 ###

脚本中使用以下配置传递至 `SHBuild` ：
```
: ${SHBuild_BuildOpt:="-xj,8"}
: ${SHBuild_LogOpt:="-xlogfl,192"}
: ${SHBuild_Opt:="${SHBuild_LogOpt} ${SHBuild_BuildOpt}"}
```
因此可以直接用 `export` 或直接在命令行指定变量覆盖默认行为，如
```
SHBuild_BuildOpt=-xj,2 Tools/install-sysroot.sh
```
使用 2 个并行线程构建。

### 应用程序构建脚本 ###

可以利用工具脚本 `SHBuild-BuildApp.sh` 来构建特定_配置_ 下使用 YSLib 库和基础环境开发的应用程序。此脚本位于 `Tools/Scripts` 目录内，会被部署到基础环境的 `usr/bin` 目录下。

**配置** 是特定用途的一组程序输出的集合。常见软件配置可以区分目标平台，是否为调试配置等。

当前总是使用 DLL 。因为基础环境构建脚本没有生成调试用库，当前不支持 `debug` 配置，但可以通过手动部署缺少的 DLL 变通。

当前只支持构建，不支持部署。

**使用说明**
 * 使用 `--help` 作为第一个参数调用此工具脚本查看选项和说明。
 * 可以添加基础环境到 `PATH` 环境变量以简化脚本路径。
 * 新建一个 GNU bash 脚本（以下称为_用户构建脚本_ ），通过 `source` 或 `.` 包含此脚本（若无法在 `PATH` 找到，需要使用完整路径）简化构建。
 * 若有必要，在**source 行之前**设置 `SHBuild_AppBaseDir` 变量为指定输出文件所在的目录的**完整路径** ，如
```
SHBuild_AppBaseDir="`dirname "$0"`/../build"`
```
指定相对于用户构建脚本上一层目录的build子目录下作为基准输出路径。若不显式设置此变量，工具脚本会指定其默认值为用户构建脚本所在的目录。
 * 工具脚本已经导出了用于链接器的包含 YSLib 库命令行参数的变量 `LIBS` 。若有必要，可以重新赋值。
 * 调用函数 `SHBuild_BuildApp` ，加入必要的参数调用 SHBuild 。此函数隐含调用参数包括 `-xid,include` 和编译器的库配置（包含路径以及使用 DLL 需要的宏定义 `-DYF_DLL -DYB_DLL` ），无需重复输入。特别注意，此函数执行**以输出基准路径作为当前工作目录**，需要以此为基准指定源文件路径（ SHBuild 使用的 SRCPATH 参数）。
 * 类似地，仍可使用 `--help` 作为第一个参数调用用户构建脚本查看选项和说明。
 * 用户构建脚本的第一个参数为 `-c名称` 的形式时，指定名称为**配置名**。传递给 SHBuild 指定使用 `.配置名` 相对路径（无需另外指定 `-xd,` 参数）。如 `-cdebug` 指定输出路径为 `.debug` 。省略此项默认配置名为 `shbuild` 。
 * 调用用户构建脚本开始构建。同 SHBuild 一样可以使用参数进行调整，如 `-xj,2` 指定 2 个并行线程构建。
 * YSTest 支持使用脚本 `YSTest/SHBuild-YSTest.sh` 构建（需要指定 `PATH` ），可作为例子参考。

