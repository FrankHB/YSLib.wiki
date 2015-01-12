# About/概要

The YSLib Project is a project of platform-neutral framework consists of several multi-licensed open source libraries. See LICENSE.TXT in the source directory for licensing affairs.

It is aiming to develop native applications in a naturally cross-platform manner.

The main part(except libraries not being maintained in this project) of the libraries is coded in C++, which is strictly conforming to ISO/IEC 14882. (For features being used, see [here](StandardUsing.en-US.md) .)

It is currently in PreAlpha state. API may be not stable and ABI compatibility may not be retained between releases. See [here](Releases.zh-CN.md) for releases(zh-CN).

某平台中立的框架试做品。目前可在 NDS 模拟器 [DeSmuME](DeSmuME.en-US.md) 上测试运行（每个更新的版本通过实机iDSL测试），以及 MinGW32 上的试验性移植。使用的许可证见源代码目录中的 LICENSE.TXT 。

主要致力于以自然的方式开发跨平台本机应用。

主要部分（非此项目维护的库除外）使用 C++ 编码，严格兼容 ISO/IEC 14882 。（使用的 ISO 特性参见[这里(en-US)](StandardUsing.en-US.md) ）。

当前为 PreAlpha 状态。 API 可能不稳定，发布版本之间的 ABI 可能不兼容。已发布版本看[这里]。

## Currently supported platforms/当前支持平台

* (Nintendo/iQue) DS (arm-none-eabi)(using [DeSmuME](DeSmuME.en-US.md) to run on PC)
* MinGW32 (i686-w64-mingw32, compatible with i686-pc-mingw32)

## Pending supported platform/待定支持平台

* Android (arm-linux-androideabi)
* MinGW64 (x86_64-w64-mingw32)

## Documentation/文档

Documentation of the code can be generated using Doxygen.

The document in /doc/vsd can be viewed by Microsoft Office Visio or Microsoft Visual Studio 2013.

Other non-generated documents (all in simplified Chinese) are text files in the source directories, like Readme.txt & /doc .

Unless otherwise specified, the content of this wiki is fit for the current last master branch revision (i.e. the revision `tip` of `master` branch in the repository).

文档可使用 Doxygen 生成，参见[构建文档](BuildDocumentation.zh-CN.md)。

目录 /doc/vsd 下的文档可使用 Microsoft Office Visio 或 Microsoft Visual Studio 2013 查看。

其它详细说明见源代码目录中的说明文档以及 /doc 目录，以及以下列出的条目。

除非另行约定，本 wiki 的内容适合当前最新的主分支版本（即版本库 `master` 分支标识为 `tip` 的版本）。

# Contents(zh-CN)/主题目录

* [入门](GettingStarted.zh-CN.md)
* [项目依赖性](ProjectDependencies.zh-CN.md)
* [结构和特性](Features.zh-CN.md)
* [开发说明](Development.zh-CN.md)
	* [先决条件](Prerequisitions.zh-CN.md)
	* [获取源代码](GettingSources.zh-CN.md)
		* [已经发布的版本](Releases.zh-CN.md)
		* [归档](Archives.zh-CN.md)
	* [构建](Build.zh-CN.md)
		* [构建文档](BuildDocumentation.zh-CN.md)
	* [运行](Run.zh-CN.md)
	* [Sysroot](Sysroot.zh-CN.md)
* 工具
	* [SHBuild](Tools/SHBuild.zh-CN.md)
	* [RevisionPatcher](Tools/RevisionPatcher.zh-CN.md)
	* [脚本](Tools/Scripts.zh-CN.md)
* [YDE](YDE.zh-CN.md)
* [教程](Tutorial.zh-CN.md)

# Contacts/联系方式

* 发邮件到[frankhb1989@gmail.com](mailto:frankhb1989@gmail.com)
* 在[贴吧](http://tieba.baidu.com/f?kw=%BB%C3%A4%CE%C9%CF%B5%DB)发贴/Post [here](http://tieba.baidu.com/f?kw=%BB%C3%A4%CE%C9%CF%B5%DB)

# Copyright of this wiki

© 2014 [FrankHB](mailto:frankhb1989@gmail.com) and wiki editors.

Except where otherwise specified explicitly, materials in this repository are licensed under following terms:

[![http://creativecommons.org/licenses/by-sa/4.0/](http://i.creativecommons.org/l/by-sa/4.0/88x31.png "license")](http://creativecommons.org/licenses/by-sa/4.0/)

This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/ "CC-BY-SA 4.0").

# Rules to edit this wiki

See [here](WikiRules.en-US.md).

