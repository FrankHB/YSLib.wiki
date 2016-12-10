# 概要

本文档记录发布工程(relese engeneering) 相关的规则和历程。

发布策略控制版本更新。

# 分支(branching)

一个项目可有多个分支(branch) ，包括至少一个保持工作进行的活动(active) 分支。

发布时使用活动分支，以项目版本库的分支为准。

当前只有主分支(master branch) 。

# 标识(identification)

阶段(phase) 标识连续的版本，描述一个分支在一个时期内版本的发布状态。

当前位于 Alpha 非正式发布阶段。

## 迭代阶段(iteration phase)

迭代阶段是工程意义上的版本标识，适用于所有在开发、测试和维护生命周期中的分支，包括仅包含开发和测试版本的场合。

PreAlpha 阶段不对 API （应用程序编程接口）稳定性进行任何保证。

Alpha 阶段尽量保证公开 API 的非向后兼容的修改最小化，但仍然不保证兼容。

Beta 阶段保证主要项目的 API 向后兼容性。非兼容的改动视为缺陷。

Beta 阶段开始提供面向非开发者的部署方案。

允许在每个迭代周期中按以上顺序补充新的阶段。

关于项目内的提交版本(revision) ，详见项目文档 `doc/Dependencies.txt` 的约定。

## 发行阶段(release phase)

发行阶段使用的版本标识是被用户用于区分产品特性的标识。

正式标记形式为以 `V` 起始，跟随符合[语义化版本](http://semver.org/lang/zh-CN/)规范**语法**的版本号。

### 非正式版

非正式版的版本号小于 1.0.0 ，不保证任何平台上的 ABI （应用程序二进制接口）兼容性。

所有非正式版共享一组迭代阶段。

### 正式版

正式版的初始版本号为 1.0.0 。

正式版提供版本检查的 API 。

版本号同时符合语义化版本规范的**语义**：在语言实现保持兼容的前提下，相同主版本号的发布应保持 ABI 向后兼容。

**注意** 非标记为发布版本的开发版本不需要保证以上要求。

正式版对应的开发和测试版本使用以上除 PreAlpha 以外的阶段，具有上述相同的要求。

# 支持策略

支持策略基于发布规则。

当前仅对最新的非正式版及版本库活动开发分支上的最新提交版本(tip) 提供公开支持。

正式版适用的规则另行具体指定。

# 持续集成(continuous integration)

## 构建

提供有限的构建自动化(build automation) 支持。

关于使用的构建工具，参见[先决条件](Prerequisitions.zh-CN.md)，并参见[构建](Build.zh-CN.md)过程。

在宿主环境下使用项目内自行开发的工具支持，参见 [SHBuild](Tools/SHBuild.zh-CN.md) 和 [Sysroot](Sysroot.zh-CN.md) 。

# 里程碑和路线图

本节略述发布版本的目标。关于发布版本的发布注记(release note) ，参见源代码中的 `Readme.zh-CN.txt` ；关于提交版本的详细变更记录(change log) ，参见项目文档 `doc/ChangeLog.*.txt` 。

## 已实现的重要特性

### PreAlpha

实现平台中立的基础设施和 GUI 。

* **PreAlpha 1** 实现可在 DS 和 DeSmuME 运行的 GUI 程序。
* **PreAlpha 2** 完善 GUI 部件并提供框架。
* **PreAlpha 3** 支持 MinGW32 移植和动态库：平台中立设计的验证实现。
* **PreAlpha 4** 支持基于 NPL 的配置设置和运行时加载的 GUI 。
* **PreAlpha 5** 支持桌面程序特性：界面风格、动画及分离构建等。

### Alpha

* **0.6** 支持宿主环境下的 [SHBuild](Tools/SHBuild.zh-CN.md) 自举 [Sysroot](Sysroot.zh-CN.md) 部署。
* **0.7** 完善接口和实现行为以支持宿主环境下的 YSLib 多个映像实例共存。
	* 每个映像实例包括动态库和配置文件等[运行时支持环境](Run.zh-CN.md)。
	* 映像实例可以是 Sysroot ，也可以手动部署。
	* 不要求映像实例具有相同的版本。
	* 当前对环境变量透明；必要时，仍需手动指定 `PATH` 。
	* 当前全面支持仅限 MinGW32 ：配置位置不再依赖当前工作目录。

## 重点计划目标

* **0.8** 计划支持多个运行时实例共存和基于 Sysroot 的自动化部署方案。

# 待定事项(TODOs)

版本发布的待定事项参照上述目标。

[贡献到问题跟踪系统](Home.zh-CN.md)的内容可能包含特性请求和没有立刻解决的缺陷记录，其实现会被考虑列入待定事项。

完整列表当前仅被内部参照，没有公开。

# 版本发布记录

## Alpha 发布页

### 0.6

http://tieba.baidu.com/p/3747376832 。

http://www.yayabo.cn/forum.php?mod=viewthread&tid=26718 。

## PreAlpha 测试前期发布页

### PreAlpha 1

http://tieba.baidu.com/p/767225536 。

http://www.yayabo.cn/forum.php?mod=viewthread&tid=3878 。

### PreAlpha 2

http://tieba.baidu.com/p/1043526998 。

http://www.yayabo.cn/forum.php?mod=viewthread&tid=17543 。

### PreAlpha 3

http://tieba.baidu.com/p/1511876559 。

http://www.yayabo.cn/forum.php?mod=viewthread&tid=22988 。

### PreAlpha 4

http://tieba.baidu.com/p/2288320823 。

http://www.yayabo.cn/forum.php?mod=viewthread&tid=25961 。

### PreAlpha 5

http://tieba.baidu.com/p/3069607390 。

http://www.yayabo.cn/forum.php?mod=viewthread&tid=26450 。

