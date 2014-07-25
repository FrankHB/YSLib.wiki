# About/概要 #

The YSLib Project is a project of platform-neutral framework consists of several multi-licensed open source libraries. See LICENSE.TXT in the source directory for licensing affairs. (For other license, send mail to <frankhb1989 at gmail.com>, or post at http://tieba.baidu.com/f?kw=%BB%C3%A4%CE%C9%CF%B5%DB .)

Currently supported platforms:

 * (Nintendo/iQue) DS (using [DeSmuME](DeSmuME.en-US) to run on PC)
 * MinGW32 (i686-w64-mingw32)

**Note: DeSmuME svn4030 or later would wrongly ignore the --cflash-path option on loading MPCF image. So make sure the settings in Emulator -> GBA slot specifies the correct path.
**

The main part(except libraries not being maintained in this project) of the libraries is coded in C++, which is strictly conforming to ISO/IEC 14882. (For features being used, see [here](StandardUsing.en-US) .)

Documentation of the code can be generated using Doxygen.

The document in /doc/vsd can be viewed by Microsoft Office Visio or Microsoft Visual Studio 2013.

Other non-generated documents (all in simplified Chinese) are text files in the source directories, like Readme.txt & /doc .

某平台中立的框架试做品。目前可在 NDS 模拟器 [DeSmuME](DeSmuME.en-US) 上测试运行（每个更新的版本通过实机iDSL测试），以及 MinGW32 上的试验性移植。

关于许可证，见源代码目录中的 LICENSE.TXT 。（要使用其它许可证，可以发邮件到<frankhb1989@gmail.com> 或在 http://tieba.baidu.com/f?kw=%BB%C3%A4%CE%C9%CF%B5%DB 发贴。）

**注意：DeSmuME svn4030 及之后版本会在载入 MPCF 映像时错误地忽略 --cflash-path 选项，以 仿真 -> GBA 插槽 菜单中的设置指定正确的路径。
**

主要部分（非此项目维护的库除外）使用 C++ 编码，严格兼容于 ISO/IEC 14882 。（使用的 ISO 特性参见[这里](StandardUsing.en-US) ）。

目录 /doc/vsd 下的文档可使用 Microsoft Office Visio 或 Microsoft Visual Studio 2013 查看。

其它详细说明见源代码目录中的说明文档以及 /doc 目录。

# 测试前期发布页/PreAlpha Release for Test(zh-CN) #

## PreAlpha 1 ##

http://tieba.baidu.com/p/767225536 。

http://www.yayabo.cn/forum.php?mod=viewthread&tid=3878 。

## PreAlpha 2 ##

http://tieba.baidu.com/p/1043526998 。

http://www.yayabo.cn/forum.php?mod=viewthread&tid=17543 。

## PreAlpha 3 ##

http://tieba.baidu.com/p/1511876559 。

http://www.yayabo.cn/forum.php?mod=viewthread&tid=22988 。

## PreAlpha 4 ##

http://tieba.baidu.com/p/2288320823 。

http://www.yayabo.cn/forum.php?mod=viewthread&tid=25961 。

## PreAlpha 5 ##

http://tieba.baidu.com/p/3069607390 。

http://www.yayabo.cn/forum.php?mod=viewthread&tid=26450 。

# Development/开发 #

## Prerequisites/先决条件 ##

特定历史版本依赖的环境/平台库版本见文档。

### PC/DS(DS) ###

* ARM 目标平台 C/C++ 交叉编译环境
* GNU make 3.78 或以上版本
* DeSmuME（尽可能使用 SVN 最新版本，注意2010年的正式版仍然有 libnds 兼容性等问题； 2012-01-01 注：svn4030 开始的版本因为 MPCF 忽略 --cflash-path 的 bug 无法通过命令行读文件）

建议使用发布时最新版本的 [devkitPro](http://devkitpro.org/) 。

### PC(MinGW32) ###

Microsoft Windows XP 或以上版本操作系统。 MinGW 工具链，包含 G++ 4.7.2 或以上。 

## Getting Source Code/获取源代码 ##

安装 [Mercurial](http://mercurial.selenic.com/) ，使用命令行
```
hg clone https://bitbucket.org/FrankHB/yslib yslib
```
或
```
hg clone https://yslib.googlecode.com/hg/ yslib
```
得到源代码的本地副本。

或者安装客户端（如 [TortoiseHg](http://tortoisehg.bitbucket.org/) ）得到源代码的副本。

具体使用参考软件附带的手册。

也可以在以下归档中获得特定发布版本的源代码。

## Archives/归档 ##

### Naming Convention/命名规约 ###

文件名使用 [体系结构名-]包名-版本[-配置].后缀 。“[]”中为可选项。

对于二进制文件和库文件，体系结构名使用目标三元组(target triplet)分类：platform-OS-toolchain ；不限定体系结构的使用 "any" 。

### 二进制文件/Binaries ###

说明：

 .nds 可以直接在 DeSmuMe 中运行，但需要指定 MPCF 路径。

 .exe 依赖于下述 lib 类型和 [mingw-builds](http://sourceforge.net/projects/mingwbuilds) 中的运行时动态库文件(libgcc-sjlj/libstdc++/libwinpthread) 。

下载：

 http://pan.baidu.com/s/1mgjxaY0#dir/path=%2FShared%2FYSLib%2Fbin


依赖项下载：

 build 400 依赖的镜像可在：http://pan.baidu.com/share/link?shareid=190095&uk=3808735454#dir/path=%2FShared%2Fsf.net%2Fmingwbuilds 下载 x32-4.8.0-release-posix-sjlj-rev0.7z 。


### 文档/Documentation ###

 Doxygen 生成的 HTML 文档。

下载：

 http://pan.baidu.com/s/1mgjxaY0#dir/path=%2FShared%2FYSLib%2Fdoc

### 库文件/Libraries ###

 /any 包含平台无关的文件，即头文件和运行时需要加载的数据文件。

其它目录中为已编译的库文件。

下载：

 http://pan.baidu.com/s/1mgjxaY0#dir/path=%2FShared%2FYSLib%2Flib

### 源代码包/Source Pack ###

已经打包好的源代码。

下载：

 http://pan.baidu.com/s/1mgjxaY0#dir/path=%2FShared%2FYSLib%2Fsrc

## Project Dependencies/项目依赖性 ##

示例项目 YSTest 在 DS 上依赖 YSTest_ARM7 和 YSTest_ARM9 两个项目， YSTest_ARM9 依赖于 YFramework ；在 MinGW32 上直接依赖 YFramework 。

 YFramework 依赖 YBase 。

要手动增加库，把相应的 .a 文件加入相应的 lib 目录下，否则需要手动修改对应的 Makefile 。

### Output Path/生成路径 ###

设 $(Configuration) 是生成配置名称，则各个项目生成的文件在项目的 $(Configuration) 子目录下。

默认生成配置名称可以是 debug 或 release（注意此项的大小写会在 Makefile 中表现出区别）。

编译中间文件在项目的 bulid 子目录下。

## Building/构建 ##

### Microsoft Visual Studio ###

源代码包含 Microsoft Visual Studio 2012/2013 解决方案 .sln 文件。可以直接生成解决方案。注意若修改被依赖项目代码后直接生成，依赖项目也不会重新编译，需要手动清除或重新编译。

当前包含了平台中立项目（便于源代码管理，不实际生成）、 DS 项目和 MinGW32 项目，但仅支持生成 DS 平台文件（需要 devkitPro 支持）。

### Code::Blocks ###

从 b217 (2011-06-13) 起支持。

源代码包含 Code::Blocks 工作空间 .workspace 文件。

当前包含了平台中立项目（项目名不含下划线，便于源代码管理，不实际生成）、 DS 项目和 MinGW32 项目，支持构建 DS 项目和 MinGW32 项目，每个分别包含 debug 和 release 配置。除此之外， MinGW32 项目还支持 debug_DLL 配置和 release_DLL 配置，用于生成动态链接库或使用动态链接库生成可执行文件。

对于 DS 可以分别编译其它各个项目，但不能运行。可以在工具菜单添加 DeSmuME 命令行运行。

### Command lines/命令行 ###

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

注意项目依赖性以确定生成顺序：

 YSLib 依赖于 YCLib ；

 YSTest_ARM9 依赖于 YSLib ；

 YSTest 依赖于 YSTest_ARM7 和 YSTest_ARM9 。

## Running/运行##

环境变量 NDSEmulator 为 DeSmuME 可执行文件的绝对路径，运行命令行类似
```
$(NDSEmulator) $(TargetPath) --cflash-path=H:\NDS\efsroot
```

这里 H:\NDS\efsroot 是 .nds 获取的文件系统默认目录，可以自行定义，运行时会加载其中的内容。


# Structure & Features/结构与特性 #

 * YBase ：YFramework 基础库
  * YStandardEx ： YFramework 标准扩展库
   * TypeOperation： C++ 类型操作
   * Variadic ： C++ 变长参数相关操作
   * Cast ： C++ 转换模板
   * Examiner ： C++ 类型操作检测
   * Memory ： 存储和智能指针特性
   * Utilities ：实用设施
   * Operators ：重载操作符
   * Functional ：函数和可调用对象
   * Algorithms ：泛型算法
   * Iterator ：通用迭代器
   * Containers ：通用容器操作
   * Any ：动态泛型类型
   * AnyIterator ：动态泛型迭代器
   * String ：ISO C++ 标准字符串扩展
   * Path ：抽象路径模板
   * Rational ：有理数运算
   * CAssert ： ISO C 断言/调试跟踪扩展
   * CStandardIO ： ISO C 标准输入/输出扩展
   * CString ： ISO C 标准字符串扩展
  * LibDefect ：标准库修正
  * YTest ：YFramework 基础测试库
 * YFramework ： YFramework 框架库
  * CHRLib ：字符编码处理库
   * 编码标识
   * 目前支持 UTF-8/UCS-2/UCS-4/GBK ，可扩充
   * 默认编码 UTF-8
  * YCLib ： YSLib 基础库
   * Platform ：平台定义
   * 平台相关 API 封装
   * 平台相关硬件抽象
   * Win32 专用接口（略）
  * YSLib ：YShell 库（主体，暂定）
   * Adaptor ：适配器层
    * Configuration ： 库配置
    * YReference ：智能指针封装（基于 Loki 实现【已移除】/使用 ISO C++11 标准库）
    * 简单的内存调试设施
    * 附加容器（可选 Loki 的 yasli 容器，默认不启用）
    * Anti-Grain Geometry 2.4 移植（修复了一处在 2.5 仍然存在的 bug ），因在 DS 上效率太低所以默认不启用【已移除】
    * Font ：字体管理（基于 FreeType 2 实现）
    * Image ：平台中立的图像输入和输出（基于 FreeImage 实现）
   * Core ： YSLib 核心
     * YException ：异常类型
     * 值对象和节点
     * YEvent ：事件类型和事件回调（类 C# 的调用风格）
     * YString ：字符串处理
     * YGDIBase ：基础图形支持
      * 屏幕几何对象类型
      * 二维图形接口上下文
     * YMessage ：消息类型和消息队列
     * YDevice ：基本设备抽象
     * YShell ：程序框架抽象
     * YApplication ：应用程序抽象
   * Service ：YSLib 服务
    * YTimer ：计时器
    * YFile ：文件抽象
    * YFile`_`(Text) ：文本文件抽象
    * YGDI ：图形设备接口（基于 YSLib 核心->基础图形支持）
    * YDraw ：矩形填充、直线和圆的光栅化
    * YBlit ：块操作
    * TextBase ：文本逻辑对象
    * CharRenderer ：字符光栅化
    * TextRenderer 二维文本光栅化
    * TextManager ：文本资源管理
   * UI ： YSLib 用户界面
    * YComponent ：公用组件
    * YRenderer ：部件渲染器
     * 基本部件渲染器（直接绘制）
     * 缓冲部件渲染器
    * YWidgetEvent ：部件事件
     * 事件参数类型
     * 事件标识
      * 按键事件
      * 指针设备事件
      * 部件逻辑事件
     * 部件控制器
    * YFocus ：部件焦点实现
    * YGUI ：GUI 状态
     * 用户输入事件生成
     * 图形用户公共界面状态
    * YWidget ：部件
    * YControl ：控件
    * YPanel ：面板
    * YWindow ：窗口
    * WidgetIterator ：部件容器访问
    * Label ：标签
    * Selector ：单选框等
    * Scroll ：滚动条等
    * ComboList ：列表框等
    * ProgressBar ：进度条
    * Loader ：动态部件加载
    * Console ：控制台（仅简单包装平台接口）
   * NPL
    * Lexical ：词法解析
    * SContext ：上下文、值对象和节点序列化
    * Configuration ：配置读取和保存支持
   * Helper ：助手库
    * Initialization ：初始化（呈现为无用户输入的命令行，基于用户界面->控制台 ）
    * GUIShell ： GUI Shell 抽象
    * GUIApplication ： GUI 程序框架抽象
    * Host ：宿主支持
    * HostedUI ：宿主用户界面支持
    * DSMain ：DS 界面支持
 * YReader ：示例
  * ShlExplorer ：文件列表浏览
   * 控件测试：按钮点击、窗口拖曳、 FPS （伪）显示等
   * Shell 切换
  * ShlReader ：文本浏览
   * 读取并显示文本文件的内容
   * 随机跳转
   * 书签设置、读取和保存
  * HexBrowser：十六进制浏览

