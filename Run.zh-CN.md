# 准备

* 参见[构建](Build.zh-CN.md)
* 参见[开发说明](Development.zh-CN.md)
* 配置满足[先决条件](Prerequisitions.zh-CN.md)的对应平台运行环境
 
# 平台环境

**注意** 示例程序最大化地使用了 YSLib 的平台模拟特性，支持特定的[目标平台](Development.zh-CN.md)在运行时作为[宿主平台](Development.zh-CN.md)对另一平台的[平台模拟](Development.zh-CN.md)，即运行的原生示例程序和被模拟平台的原生程序保持基本相同的功能效果；但并不保证所有其它 YSLib 程序同样支持。

被正式支持的平台模拟列表如下：

* PC 模拟 DS

被非正式支持的平台模拟列表如下：

* Android 模拟 DS

# 配置文件

文件 `yconf.txt` 为 YFramework 程序的公共[配置](Tutorial/Configuration.zh-CN.md)。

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
这里指定的路径分别为数据目录路径、字体文件目录路径和字体文件路径。

## 数据目录

用于存放 YFramework 程序必要的数据以及运行时的配置。

当配置不存在时，需要数据文件时会自动生成。其中的默认路径和平台相关。数据目录的默认路径如下：

* DS ： `/Data` 目录
* Android ： SD 卡目录下的 `Data` 目录
* 其它平台：当前工作目录

**当前默认会在默认数据目录生成 `yconf.txt` ，需要修改 YFramework 的模块 Helper::Initialization 重新编译才能调整位置。此行为可能会在未来改变。**

当前可用数据文件位于源码的 `/Data` 下，可以自行复制到数据目录（配置文件不存在时，则为以上默认路径）。

对使用了 CHRLib 提供的 GBK 编码转换的程序，数据文件至少需要包括 `/Data/cp113.bin` 。

* 对 Win32 平台，初始化时使用 NLS 替代
* 若 Win32 NLS 初始化失败，或在其它平台上，则使用转换时异常退出

使用 CHRLib 转换 GBK 编码的程序若找不到 `cp113.bin` 可能会异常退出，需要在 `yconf.txt` 中指定 DataDirectory 路径，或复制到数据目录。

## 字体目录和文件路径

只要其中之一有效即可（若没有成功指定字体文件路径，则默认字体文件路径不确定）。

# 特定平台运行环境

## DS

若 `$NDSEmulator` 为模拟器 [DeSmuME](DeSmuME.en-US.md) 可执行文件的绝对路径， `$TargetPath` 为 .nds 文件的路径，运行命令行类似
```
$NDSEmulator $TargetPath --cflash-path="H:\NDS\efsroot"
```

这里 `H:\NDS\efsroot` 是模拟的文件系统根目录，可以自行定义，运行时会加载其中的内容。

**注意：DeSmuME svn4030 及之后版本会在载入 MPCF 映像时错误地忽略 `--cflash-path` 选项，以 仿真 → GBA 插槽 菜单中的设置指定正确的路径。**

在 `desmume.ini` 中有效的最小配置：
```
[GBAslot]
type=1
[GBAslot.CFlash]
fileMode=0
path=H:\NDS\efsroot\
```

## Android

可使用 `adb` 命令安装 APK 包，如：
```
"$ANDROID_SDK/platform-tools/adb" -e install -r "$1"
```
此处 `-e` 指定模拟器，若使用物理机器应移除； `"$1"` 指定 APK 文件路径。

之后，在 Android 的 GUI 环境下直接运行安装的程序。

若因签名变更等原因无法覆盖安装或更新，需要先卸载后再安装。

