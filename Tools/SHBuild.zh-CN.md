# SHBuild

试验支持的命令行工具，位于 `Tools/SHBuild` ，可以用来遍历目录编译链接本机程序。当前仅支持 MinGW32/MinGW64 环境。

直接（不带参数）运行 `SHBuild` 查询使用方法和选项等说明。

当前 SHBuild 支持的命令行直接传递给后端，若需要构建复杂项目，可以使用其它的脚本支持。

运行脚本 `Tools/SHBuild-build.sh` 生成 SHBuild 可执行文件，然后使用 `SHBuild-YSLib.sh` 生成本机 `release` （非调试）配置的静态库和动态库。暂时不支持其它配置。

运行脚本 `Tools/SHBuild-self-host.sh` 自举测试使用上述脚本编译得到的 `SHBuild` 。

关于使用 `bash` 构建库、测试项目和用户程序，以及基于 SHBuild 上的，参见[关于 **MinGW sysroot** 的说明](../Sysroot.zh-CN.md)。

