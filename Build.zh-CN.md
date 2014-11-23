# 准备 #

 * 参见[开发说明](Development.zh-CN.md)。
 
# 构建 #

本文档描述构建项目的默认目标：库和示例程序。

另见[构建文档](BuildDocumentation.zh-CN.md)。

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

