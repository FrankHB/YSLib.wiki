# 准备

* 参见[开发说明](Development.zh-CN.md)
* 参见[项目依赖性](ProjectDependencies.zh-CN.md)了解子项目之间的联系
 
# 外部依赖项构建

这是可选的。若已获取库文件，可以跳过。

进入 `3rdparty` 对应库的目录查看 `Readme` 文件说明。按此说明进行构建，一般方法为：
* 自行获取指定的公开发行的源码
* 复制 `3rdparty` 库的目录中的文件到源码，替换源码中的原始文件
* 运行指定的构建脚本命令行

# 库和示例程序构建

以下描述构建项目的默认目标：库和示例程序。

另见[构建文档](BuildDocumentation.zh-CN.md)。

## SHBuild

宿主平台的建议方式。

详见 [SHBuild](Tools/SHBuild.zh-CN.md) 和 [Sysroot](Sysroot.zh-CN.md) 。

build 600 起用于发布和测试的二进制文件使用此方式构建。

## Microsoft Visual Studio

源代码包含 Microsoft Visual Studio 2012/2013 解决方案 .sln 文件。可以直接生成解决方案。注意若修改被依赖项目代码后直接生成，依赖项目也不会重新编译，需要手动清除或重新编译。

当前包含了平台中立项目（便于源代码管理，不实际生成）、 DS 项目和 MinGW32 项目，但仅支持生成 DS 平台文件（需要 devkitPro 支持）。

## Code::Blocks

从 b217 (2011-06-13) 起支持。

源代码包含 Code::Blocks 工作空间 .workspace 文件。

当前包含了平台中立项目（项目名不含下划线，便于源代码管理，不实际生成）、 DS 项目和 MinGW32 项目，支持构建 DS 项目和 MinGW32 项目，每个分别包含 debug 和 release 配置。除此之外， MinGW32 项目还支持 debug_DLL 配置和 release_DLL 配置，用于生成动态链接库或使用动态链接库生成可执行文件。

对于 DS 可以分别编译其它各个项目，但不能运行。可以在工具菜单添加 DeSmuME 命令行运行。

b599 (2015-05-21) 起支持通过[脚本 GenerateProjects.sh](Tools/Scripts.zh-CN.md) 生成 .cbp 文件。这些文件以后仅保证在[发布版本](Releases.zh-CN.md)更新。

build 600 前用于发布和测试的二进制文件使用此方式构建。因为编译时使用的文件路径不同等原因，构建的二进制文件和 SHBuild 不完全等价。

## 命令行（适用于 DS 等使用 Makefile 的平台）

设 $(Configuration) 是生成配置名称，则

在各个项目目录下运行
```
make -r BUILD=$(Configuration)
```
即可生成。

在各个项目目录下运行
```
make -r BUILD=$(Configuration) rebuild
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
 
