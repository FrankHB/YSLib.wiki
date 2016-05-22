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

**需要修改 YFramework 的模块 Helper::Initialization 重新编译才能默认设置。此行为可能会在未来改变。**

当配置不存在时，需要配置文件 `yconf.txt` 时会自动生成。其所在目录的默认路径和平台相关，如下：

* Win32 ：程序映像所在的目录
* Android ： SD 卡目录（自动检测 `/sdcard` 、 `/mnt/sdcard` 或 `/storage/sdcard0` 之一）
* 其它平台：当前工作目录
 
在 Win32 上一个正确的配置文件的内容可能是这样的：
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

通过 `yconf.txt` 中项 `DataDirectory` 的值指定数据目录的路径。

自动生成的配置中数据目录的默认路径如下：

* DS ： `/Data` 目录
* Win32 ：同默认生成配置文件所在的目录
* Android ： SD 卡目录（自动检测同上）下的 `Data` 目录
* 其它平台：当前工作目录

当前可用数据文件位于 YSLib 项目的 `/Data` 下，可自行复制到数据目录。

### CHRLib 的 GBK 转换例程初始化

对使用 CHRLib 提供的 GBK 编码转换的程序，需保证数据目录下存在数据文件 `cp113.bin` 。

对 Win32 平台， CHRLib 初始化 GBK 转换例程读取数据文件失败时，首先尝试使用 NLS 替代：

* 通过读取注册表取得 NLS 文件路径，默认为系统目录下的 `C_936.NLS`
* **注意** 并非所有 Windows 安装带有指定的 NLS 文件。例如，某些版本的 64 位 Windows 10 可能在 `%windir%\system32\C_936.NLS` 但不存在 `%windir\SysWOW64\C_936.NLS` 。由于 64 位 Windows 默认[对系统目录重定向](https://msdn.microsoft.com/en-us/library/windows/desktop/aa384187.aspx)，导致 32 位的 YFramework 初始化找不到注册表指定的默认 NLS 文件。当前不特别处理这种情况，因此 NLS 不可用。
* 若 Win32 NLS 初始化仍然失败，则 CHRLib 初始化 GBK 转换例程失败。

对其它平台，数据文件读取失败则 CHRLib 初始化 GBK 转换例程失败。

初始化失败后，使用 CHRLib 转换 GBK 编码的程序在调用转换例程时抛出异常，可能导致程序非正常退出。

## 字体目录和文件路径

只要其中之一有效即可（若没有成功指定字体文件路径，则默认字体文件路径不确定）。

自动生成的配置中字体文件的默认路径如下：

* DS ： `/Font/FZYTK.ttf`
* Win32 ：系统字体目录下的 `SimSun.ttc`
* Android ： `/system/fonts/DroidSansFallback.ttf`
* Linux ： `./SimSun.ttc`

自动生成的配置中字体目录的默认路径如下：

* DS ： `/Font` 目录
* Android ： `/system/fonts` 目录
* 其它平台：同数据目录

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

