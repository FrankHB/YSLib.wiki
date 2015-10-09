# 概要

YSLib 项目是一个提供多个开源库组成的平台中立框架的项目，主要致力于以自然的方式开发跨平台本机应用。

使用的许可证见源代码目录中的 LICENSE.TXT 。

主要部分（非此项目维护的库除外）使用 C++ 编码，严格兼容 ISO/IEC 14882 。（使用的 ISO 特性参见[这里(en-US)](StandardUsing.en-US.md) ）。

当前为 PreAlpha 状态。 API 可能不稳定，发布版本之间的 ABI 可能不兼容。已发布版本看[这里](Releases.zh-CN.md)。

## 当前支持平台

* (Nintendo/iQue) DS (arm-none-eabi)（在 PC 上使用[DeSmuME](DeSmuME.en-US.md)运行）
* MinGW32 (i686-w64-mingw32, compatible with i686-pc-mingw32)

## 待定支持平台

* Android (arm-linux-androideabi)
* MinGW64 (x86_64-w64-mingw32)
* Linux32 (i686-linux-gnu)
* Linux64 (x86_64-linux-gnu)

## 文档

### YSLib 项目中的文档

文档可使用 Doxygen 生成，参见[构建文档](BuildDocumentation.zh-CN.md)。

当前源代码中的 Doxygen 命令主要编码为简体中文。未来计划使用 Doxygen 的 `~[LanguageId]` 命令生成多种语言的文档。其它注释主要使用英文。

目录 `/doc/vsd` 下的文档可使用 Microsoft Office Visio 或 Microsoft Visual Studio 2013 查看。

其它非生成的文档版本库中的文本文件，如 `Readme.zh-CN.txt` 和 `/doc` 目录下的文件，主要供项目维护者参考。

### 关于本 wiki

本 wiki 是和 YSLib 项目关联的项目。本 wiki 和 YSLib 项目组成了同一个项目组当前仅有的两个成员，每个项目都有单独的版本库。项目组的公共文档及 YSLib 的一般用户文档主要由本 wiki 提供。 YSLib 项目中的文档主要面向维护者。两者的文档构成双向引用，即 YSLib 项目可能引用本 wiki 的内容，反之亦然。

除非另行约定，本 wiki 的内容适合当前最新的主分支版本（即版本库 `master` 分支标识为 `tip` 的版本）。

编辑本 wiki 的规则参见[这里(en-US)](WikiRules.en-US.md) 。

本页面有意引用所有本 wiki 的所有页面。

# 联系方式

* 发邮件到[frankhb1989@gmail.com](mailto:frankhb1989@gmail.com)
* 在[贴吧](http://tieba.baidu.com/f?kw=%BB%C3%A4%CE%C9%CF%B5%DB)发贴/Post [here](http://tieba.baidu.com/f?kw=%BB%C3%A4%CE%C9%CF%B5%DB)

