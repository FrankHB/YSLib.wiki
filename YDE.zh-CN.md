# 概述

　　YDE 是 YSLib Desktop Environment 的简称，预期作为一个基于 YFramework 的桌面环境。

　　当前是一个 YSLib 的顶级子项目，构建需要 [Sysroot](Sysroot.zh-CN.md) 支持。

　　YDE 包含一系列的*包(package)* 在单独的目录中作为次级子项目。

# 构建

　　当前只提供 `build-all.sh` 使用 [SHBuild-BuildApp.txt](Tools/Scripts.zh-CN.md) 构建所有包。

## 准备

* 参见[开发说明](Development.zh-CN.md)
* 参见 [Sysroot](Sysroot.zh-CN.md) 和[入门](GettingStarted.zh-CN.md) 的说明配置环境，确保 Sysroot 部署的 `usr/bin` 目录在 `PATH` 中
* 运行 `build-all.sh` ，可以提供参数

　　构建的结果参见 `SHBuild-BuildApp.txt` 的文档。
 
# 包列表

* ImageBrowser 图像浏览工具
* Clock 模拟时钟

# 运行

　　参见[运行](Run.zh-CN.md)了解所有基于 YFramework 的程序的说明。

**使用配置 `yconf.txt` ，详见[关于运行的说明](Run.zh-CN.md)。**

## ImageBrowser

　　运行程序会打开命令行第一个参数作为路径的文件。支持从资源管理器拖拽到程序。

　　支持 YFramework 支持的图像格式：

* BMP
* GIF
* PNG
* 非渐进 JPEG

　　支持滚轮缩放。

　　单击右上角退出按钮退出程序。

　　右键单击界面其它部分弹出上下文菜单。有以下菜单项：

* 退出：关闭窗口，退出程序。
* 查看原始大小：当显示的图像不是原始大小时，缩放图像到原始大小。
* 翻转：旋转 180° 。
* 顺时针旋转：顺时针旋转 90° 。
* 逆时针旋转：逆时针旋转 90° 。
* 复制：复制当前显示的（可能经过缩放的）图像内容到剪贴板。

　　旋转时保持图像中心位置不变。

　　中键单击界面其它部分查看原始大小。

　　支持键盘快捷键：

* `Ctrl+C` 复制

## Clock

　　右键单击界面退出程序。

