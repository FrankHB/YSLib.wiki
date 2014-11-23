# 项目依赖性 #

示例项目 YSTest 在 DS 上依赖 YSTest_ARM7 和 YSTest_ARM9 两个项目， YSTest_ARM9 依赖于 YFramework ；在 MinGW32 上直接依赖 YFramework 。

 YFramework 依赖 YBase 。

要手动增加库，把相应的 .a 文件加入相应的 lib 目录下，否则需要手动修改对应的 Makefile 。

## 生成路径 ##

设 $(Configuration) 是生成配置名称，则各个项目生成的文件在项目的 `$(Configuration)` 子目录下。

默认生成配置名称可以是 `debug` 或 `release`（注意此项的大小写会在 `Makefile` 中表现出区别）。

编译中间文件在项目的 `bulid` 子目录下。

