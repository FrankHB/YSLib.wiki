# 导航

　　[YSLib 是什么？](Home.zh-CN.md)

　　返回[目录](Contents.zh-CN.md)查看其它内容。

# 目标读者

　　本文预期的读者是对了解如何使用 YSLib 创建项目感兴趣的**开发者**。

## 基础知识

　　本文假定读者已经掌握或了解以下知识，不详细展开讨论：

* 计算机体系结构常识
* 了解规范 C++ 语言的标准（ISO/IEC 14882）
* 了解什么是语言的实现（如编译器和链接器等）并掌握常见实现的使用方法（如 G++ 命令行）
* 有必要时，能避免依赖只在特定实现支持的方言特性

# 概要

　　本文档说明开发 YSLib 程序的简易操作。以下仅提供操作步骤和主要意义的解释。

**注意** 若需自行定制构建，参照以下引用的文档的全文，而非某个特定章节；再按照[构建](Build.zh-CN.md)中的步骤执行。

　　当前只有关于 Windows 下使用 MinGW32 的内容，基于 MSYS2 环境。

# 环境配置

　　使用 YSLib 开发需要配置 YSLib 环境，以确保 YSLib 的库和相关环境可用。

　　当前建议直接在本机环境中从源代码构建安装 YSLib ，参照以下步骤和要点：

* 参照[先决条件](Prerequisitions.zh-CN.md)的**PC(MinGW32)**一节给出的链接下载 MSYS2 并配置环境，执行脚本安装所需的工具；或者参照**PC/Linux**一节配置 Linux 开发环境。
* [获取源代码](GettingSources.zh-CN.md)。
	* 若直接从版本库获取，直接构建可能找不到库而在链接时失败。可以自行参照文档构建缺少的外部依赖项，或[从归档仓库下载](Archives.zh-CN.md)二进制文件放置到指定的库文件路径中，详见[开发说明](Development.zh-CN.md)。
	* 文件不包含 POSIX 权限。若需在依赖文件权限的环境（包括典型的 Linux 环境）中直接运行 shell 脚本，需确保（可能被间接调用的）脚本文件可执行，如运行 `find Tools -type f -name "*.sh" -exec chmod +x {} \;` 。
* 参照 [Sysroot](Sysroot.zh-CN.md) ，运行 `Tools/install-sysroot.sh` 脚本以构建 YSLib 并安装头所需的文件，得到 Sysroot 环境。然后，把 `sysroot/usr/bin` 目录的完整路径加入 `PATH` 环境变量（一般应添加在最前端）。
	* **注意** 除非了解确切的作用，不要添加 YSLib 中的其它目录到 `PATH` ；添加不合适的目录可能会导致脚本运行失败。

# 开发基础

　　以下介绍使用 YSLib 开发须知的基础要点，并说明如何开发示例程序。

## 控制台程序和图形用户界面(GUI) 程序

　　需要注意，在 Windows 中控制台程序仍然可以包含 GUI 。

　　YSLib 支持各种用户应用程序。为了简便起见，以下只介绍 GUI 程序的使用。更具体的说明参见 [Windows 子系统](Prerequisitions.zh-CN.md)。

## 编写 Hello World 程序

　　新建 C++ 源文件（名称任意，但需要[以 `.cpp` 等作为扩展名以保证 SHBuild 作为 C++ 源文件处理](Tools/SHBuild.zh-CN.md#markdown-header-_1)），内容如下：

```
#include <YSBuild.h>
#include YFM_Helper_GUIApplication
#include YFM_YSLib_UI_Label
#include YFM_Helper_HostedUI

int
main()
{
	using namespace YSLib;
	GUIApplication app;
	UI::Label wgt({480, 360, 160, 24});

	wgt.Text = u"Hello world!";
	Host::ShowTopLevel(wgt, WS_CAPTION | WS_SYSMENU | WS_MINIMIZEBOX, 0);
	Execute(app);
}
```

### 关于头文件

　　可以安全地重复包含头文件。

　　注意到 `#include` 后可以是一个宏。这里表示路径的宏 `YFM_*` 由 `<YSBuild.h>` 保证定义，因此这个头文件需要在使用这些宏之前被包含。

　　使用宏表示 YFramework 的大多数头文件名是兼容性的需要。用户程序不需要使用这种策略，尤其是集成开发环境可能会对这样引入的头文件的修改不敏感而导致的构建遗漏。

　　MinGW32 平台的 Helper::HostedUI 的头文件已经保证包含了 `<Windows.h>` 中宿主窗口的声明，不需要显式包含。

## 使用 SHBuild-BuildApp 脚本构建程序

　　把上面的文件保存到**一个空的目录**下，以下以 `$SRC` 指定这个目录名。

　　执行以下命令：

```
bash -c "cd $SRC; . SHBuild-BuildApp.sh; SHBuild_BuildApp ."
```

　　在目录 `$SRC/.shbuild` 下找到构建好的可执行文件（具体文件名取决于源文件名），执行观察结果。

### 说明

　　`bash -c` 启动新的 shell 执行命令。

　　`cd $SRC` 切换 shell 的当前工作目录到源代码目录。

　　`. SHBuild-BuildApp.sh` 包含脚本 `SHBuild-BuildApp.sh` ，详见 [Sysroot](Sysroot.zh-CN.md) 。这里的 `.` 是 `bash` 内建包含指令，也可以替换成 `source` 。

　　`SHBuild_BuildApp .` 以表示当前工作目录（即 `$SRC` ）的 `.` 作为参数，调用上述脚本中的函数 `SHBuild_BuildApp` 。

　　`SHBuild_BuildApp` 调用 [SHBuild](Tools/SHBuild.zh-CN.md) 构建，默认会递归扫描整个目录（除了名称以 `.` 起始的子目录外）。若存在多个源文件，这些文件都会被一起编译并链接。为了避免预期以外的结果，之前要求源文件在空目录中。

### 使用自定义输出目录

　　注意 `SHBuild_BuildApp` 的参数不需要是当前目录。若直接执行以下命令：

```
bash -c ". SHBuild-BuildApp.sh; SHBuild_BuildApp $SRC"
```

　　则输出在当前工作目录下的 `.shbuild` 子目录中。

　　此外，也可以不启动新的 shell ，直接执行

```
. SHBuild-BuildApp.sh; SHBuild_BuildApp $SRC
```

　　这样 `SHBuild-BuildApp.sh` 中的函数直接被导入当前 shell ，之后可以省略这一步骤，直接调用：
```
SHBuild_BuildApp $SRC
```

　　`.shbuild` 目录可以由 `SHBuild-BuildApp.sh` 通过 `-c` 选项指定配置改变。注意 `SHBuild-BuildApp.sh` 的输出都有前缀 `.` 。如果需要任意自定义目录，直接调用 `SHBuild` 。

### 其它方法

　　也可以直接调用 `SHBuild` 或者编译器命令行，但需要手动指定调用编译器的参数以及链接的库等，较为复杂，在此从略。

### 清理

　　无论是 `SHBuild` 还是 `SHBuild-BuildApp.sh` 当前都不提供清理功能。因为包括中间文件的输出文件都在同一个输出目录中，直接删除输出的目录即可。

# 进一步阅读

　　参见[开发说明](Development.zh-CN.md)的相应章节和进阶的[教程](Tutorial.zh-CN.md)。

