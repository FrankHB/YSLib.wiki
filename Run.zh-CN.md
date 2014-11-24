# 准备

* 参见[构建](Build.zh-CN.md)。
* 参见[开发说明](Development.zh-CN.md)。
* 配置满足[先决条件](Prerequisitions.zh-CN.md)的对应平台运行环境。
 
# 运行

## 配置文件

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

## DS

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

## MinGW sysroot

### 基础环境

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

### 基础环境构建脚本的选项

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

### 应用程序构建脚本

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

