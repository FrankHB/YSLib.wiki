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

# 运行

## 配置文件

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
这里路径分别为数据目录路径、字体文件目录路径和字体文件路径。

对于使用了编码转换的一般 GUI 程序，数据文件至少需要包括 `/Data/cp113.bin` ，否则对 Win32 平台，初始化时使用 NLS 替代，其它平台异常退出。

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

