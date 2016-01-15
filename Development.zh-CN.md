# 开发说明

关于环境配置，详见[运行](Run.zh-CN.md)。当前没有其它的面向最终用户的说明。

以下为面向开发者的说明。

# 准备

* 了解[先决条件](Prerequisitions.zh-CN.md)
* [获取源代码](GettingSources.zh-CN.md)
* 了解[项目依赖性](ProjectDependencies.zh-CN.md)
* 了解[术语概要](Terminology.zh-CN.md)的体例以备参考

维护者参考的细节和一般规则详见源码中的 `doc/ProjectRules.txt` ；术语的完整定义详见源码中的 `doc/CommonRules.txt` 。

# 开发

* [构建](Build.zh-CN.md)
	* [构建文档](BuildDocumentation.zh-CN.md)
* [运行](Run.zh-CN.md)
* 使用 [Sysroot](Sysroot.zh-CN.md) 开发和部署程序

# 平台

关于**外部依赖**、**平台**、**目标平台**和**宿主平台**等概念的一般定义参见[术语概要](Terminology.zh-CN.md)。

YSLib 项目约定一个体系结构和使用的外部依赖是一个平台。

YSLib 支持不同的目标平台。类似 ISO C/C++ 的独立实现(freestanding implementation) 和宿主实现(hosted implementation) ，平台分为两类：**独立实现平台**和**宿主实现平台**。后者存在操作系统的支持而前者没有。

## 语言使用和实现要求

本节适用于本项目，不直接限制依赖项和用户程序。项目中特定部分的规则及适用性详见源码中的 `doc/ProjectRules.txt` 。

使用 ISO C++ 作为主要开发语言。

不使用和 ISO C++03 以后被接受的特性不兼容的特性，包括但不限于：

* 被取消的特性，如 `export` 关键字；
* 在 ISO C++03 中标记为 deprecated 而在之后版本去除的特性，如 const char 数组类型左值到 char* 右值的转换，
* 在 ISO C++03 中标记为 deprecated 但在之后版本重新取消 deprecated 的特性，如修饰命名空间作用域声明的 `static` ；
* 实现的 Defect Report ，如 [CWG615](http://wg21.cmeerw.net/cwg/issue615) 。

注意即使使用特定模式，一些实现也可能引入之后的 Defect Report 而不保证兼容，如 [GCC PR65890](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=65890) 。

关于精确的特性使用规则、具体使用及备选的特性的清单等，详见[标准使用（英文）](StandardUsing.en-US.md) 。

以下对语言实现的要求和支持情况适用整个项目。具体内容可能会在未来变动。

### 基准实现要求

默认基于 ISO C++11 环境，但并不要求实现完整支持所有特性。

依赖 ISO C++ 独立实现或宿主实现，附加以下要求：

* 标准库要求等同于 ISO C++11 定义的宿主实现；
* 需以下整数类型（ ISO C++11 中为可选支持）：
	* 定宽整数 `std::intN_t` 和 `std::uintN_t` （其中 N 为 8 、 16 、 32 或 64 ）；
	* 类型 `std::uintptr_t` 。
* 假定特定类型的默认构造函数无异常抛出（但不依赖异常规范的行为），当前包括：
	* `std::string` （ [WG21/N4002](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4002.pdf) 引入了显式指定 `noexcept` ，仅从标准草案 [WG21/N4296](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4296.pdf) 起有效）。
* 假定被包含在具有外部链接实体的函数体或声明命名空间作用域中外部链接名称的被 ODR 使用([odr-used]([http://eel.is/c++draft/basic.def.odr#3])) 的 lambda 表达式相同。
	* 否则会引起被包含的代码中的 lambda 在多个翻译单元 ODR 使用时[违反 ODR 引发未定义行为](http://eel.is/c++draft/basic.def.odr#6) 。此类未定义行为包括以下情形：
		* 所在函数体在 `extern inline` 函数。这被 [CWG765](http://wg21.cmeerw.net/cwg/issue765) 解决并存在于 ISO C++11 和[之后的标准文本](http://eel.is/c++draft/dcl.fct.spec#4)中。
			* 对符合 ISO C++11 及之后版本标准的实现，[这个变通](https://www.reddit.com/r/cpp/comments/40saz8/a_workaround_for_dangerous_lambda_odr_violations/) 对其中的示例代码因此是不必要的；其它情况也有代码膨胀的缺陷，不应使用。
			* 已知当前所有版本的 Microsoft VC++ 编译器都[没有实现这个特性且会在内联代码后引起未预期的行为，计划在下一版本修复](https://www.reddit.com/r/cpp/comments/40lm8o/lambdas_are_dangerous/)。
		* 命名空间作用域中的 lambda 表达式，或所在函数体在其它实体，包括函数模板、类模板的成员函数以及类模板的成员函数模板。这是[未被提交和解决的 ISO C++ 缺陷](http://stackoverflow.com/questions/34717823/can-using-a-lambda-in-header-files-violate-the-odr/34721371#34721371)。此处的假定作为用于避免这个问题。
	* 基于 [Itanium ABI](https://mentorembedded.github.io/cxx-abi/abi.html#closure-types) 的实现符合这个条件。

### 可选实现支持

允许使用 ISO C++11 以后兼容最新标准草案的正式标准中的特性（可通过 `__cplusplus` 宏和 [SG10 建议的特性检查](https://isocpp.org/std/standing-documents/sd-6-sg10-feature-test-recommendations)判断）。

## 保留名称

YSLib 项目中，除了 YBase.LibDefect 是对标准库实现的修正外，并不是语言的实现，因此公开接口遵循 ISO C++ 对保留名称的使用，如不引入以 `__` 起始的标识符。

对实现环境已经以保留标识符提供的接口，适用以下规则：

* `<ydef.h>` 提供宏包装特定实现的标识符。
* 除标准预定义的（如 `__cplusplus` ）和用于特性检查的标识符（以 `__cpp` 或 `__has` 起始），以及上述被包装时的宏定义，不在注解（作为宏 `YB_ATTR` 和 `YB_ATTR_STD` 的参数）外直接使用保留标识符。

`<ydef.h>` 和其它一些 YSLib 项目头文件保留特定的不被标准保留的标识符，详见源码中的 `doc/Definitions.txt` 。

# 库概述

YSLib 项目由多个子项目组成。其中主要的有顶级子项目： YBase 和 YFramework 。它们是开发 YSLib 应用的必备的库。每个库被构建为单独的映像（静态库或动态库）。


YSLib 的组件有些是依赖于特定平台的，但更多是**平台中立**的。关于库的组件在此的不同，详见下文的解释。

## 平台模拟

除非另行约定，文档中的狭义的“模拟”概念指程序模拟。

YSLib 项目中，**平台模拟(platform emulation)**主要指直接以运行时环境适配层嵌入宿主平台运行时，在具体程序中提供类似被模拟的目标平台的具体特性和接口。

完整的定义详见源码中的 `doc/CommonRules.txt` 。

## 外部依赖项

**外部依赖项**是不由本项目维护和单独发布的依赖项。

YSLib 项目严格使用 ISO C++ 的子集和特定实现的可选的扩展。关于依赖的语言特性，参见[这里(en-US)](StandardUsing.en-US.md) 。

在所有目标平台上，除了**系统库**外，外部依赖项是相同的，但可能使用不同的版本，也不一定按相同的配置构建。系统库的概念和 [GNU GPLv3](http://www.gnu.org/licenses/gpl.html) 的 [system library exception](http://www.gnu.org/licenses/gpl-faq.html#SystemLibraryException) 中的 system library 定义类似，在此指特定平台或操作系统提供运行时支持的、由特定第三方环境提供开发支持的外部依赖，例如提供特定平台的 ISO C++ 标准库部分实现的 libstdc++ 和提供 Windows API 实现的 GDI32 等。

除了系统库外，一部分外部依赖项可选或必须使用自行构建的（可能被修改的）版本。这些外部依赖项的修改和构建脚本位于版本库的 `3rdparty` 目录，默认按原始许可证发行。

YBase 只直接依赖 ISO C++ 标准库。

YFramework 默认依赖经过修改的 FreeType2 和 FreeImage 。其中前者当前仅修改头文件，经过特别处理和官方发布的直接构建的版本二进制兼容，可以被系统库替换。不同平台对应的静态库(`.a`)文件查找的目录如下：

* /YFramework/DS/lib
* /YFramework/MinGW32/lib-i686
* /YFramework/MinGW32/lib-x86_64
* /YFramework/Android/lib
* /YFramework/Linux/lib-i686
* /YFramework/Linux/lib-x86_64

构建 YFramework 时需包含 `3rdparty/include` 目录的头文件。 [Sysroot](Sysroot.zh-CN.md) 安装脚本 [Tools/install-sysroot.sh](Tools/Scripts.zh-CN.md) 会复制包括上面的头文件在内的文件。

当前已经使用的详细外部依赖项详见源码中的 `doc/Dependencies.txt` 。

**注意** 版本库历史中包括静态库(`.a`) 文件，但为减少版本库大小，不再更新且可能移除，使用外部源或自行构建的方式替代。参见[归档](Archives.zh-CN.md)获取单独配置或和源码目录集成的已编译的外部依赖项。版本库历史的静态库位于以下位置：

* /YFramework/DS/lib
* /YFramework/MinGW32/lib-i686
* /YFramework/Android/lib
* /YFramework/Linux/lib-x86_64

其中 Android 平台只包括 FreeType2 ， Linux 平台只包括 FreeImage 。其它平台包括 FreeType2 和 FreeImage 库文件。

关于自行构建外部依赖项的方法，参见[构建说明](Build.zh-CN.md)。

## 模块

YSLib 项目组织为一个逻辑上的树形结构，其叶节点称为**模块**。类似文件系统，非叶节点称为**模块目录**。在源码中使用**模块路径**来标识不同的模块，其分隔符为 `::` 。在 YSLib 项目下直接划分的**顶级子项目**的名称仅在必要时出现在模块路径中，完整模块路径一般从**次级子项目**的名称起始。

C 和 C++ 源码的一个模块由以下三种形式之一构成：

* 一个头文件
* 一个非头文件的源文件
* 一个头文件和对应的源文件

作为公开接口的模块是公开模块。公开模块的头文件在单独的目录中以便部署。

按 ISO C 和 ISO C++ 规定， C 或 C++ 模块中存在的非头文件的源文件和包含的头文件构成一个 C 或 C++ （预处理）翻译单元，简称**单元**。注意这里包含的头文件不仅限于模块中的头文件。

关于模块的进一步说明以及模块路径的形式文法和头文件依赖的基本规则，参见源码中的 `doc/ProjectRules.txt` 。

## 文件系统布局

作为 C++ 项目， YSLib 把每个顶级子项目的源文件和公开模块头文件分别保存在不同的目录中，即 `include` 和 `source` 。非公开模块若有头文件，也位于 `source` 。

特定于目标平台配置的代码会直接位于 `平台名` 目录下，称为**平台扩展**。对应的两个目录为 `平台名/include` 和 `平台名/source` 。

除了平台扩展的内容，文件系统目录和模块目录的每一级对应。平台扩展的模块目录名是对应平台中立部分加上后缀 `_(平台名)` 。

举例：顶级子项目 YFramework 下的次级子项目 Helper 的非平台扩展的源码在目录 `YFramework/include/Helper` 和 `YFramework/source/Helper` 中，它的 DS 平台扩展的源码位于 `YFramework/DS/include/Helper` 和 `YFramework/DS/source/Helper` 中。

提供平台扩展的次级子项目只有 YCLib 和 Helper 。

编译项目时包含的头文件是合并的，如编译器命令行 `-IYFramework/DS/include -IYFramework/include` 在一次编译中同时使用平台中立和特定于平台 DS 的模块的 YFramework 头文件。

## YSLib 及其本体

在 YBase 和 YFramework 分离之前， YSLib 是一整个库。原 YSLib 大部分仍然在 YFramework 中，仍然可称为 YSLib ，是一个 YFramework 下的次级子项目。注意和整个项目名的不同，以下称为 **YSLib 库**，以示区分。

YSLib 库中， Adaptor 用于适配特定于具体外部依赖的接口。可以通过修改其中的代码替换外部依赖，包括部分标准库兼容接口。

其它部分的接口和实现都是严格平台中立且不依赖外部特定接口而变化的，称为**本体**。本体中提供了 YSLib 的主要功能。

## Helper

如果需要开发依赖平台特定的应用，本体接口可能不足，而需要使用平台扩展。此外，可能需要一些便利功能。

在 YSLib 库之上，Helper 对此类需求提供了一致而灵活的接口。

若需要更接近特定平台实现的接口，可以使用 YCLib 及其平台扩展。

YCLib 和 Helper 在宿主实现上都提供了更加丰富的功能。

# 参考

* 源码中的 `doc/Dependencies.txt` 了解组织结构、开发规则、默认使用的外部依赖项（包括语言实现）和相关约定
* [结构和特性](Features.zh-CN.md) 中的树形结构
* 源码中的 `doc/ProjectRules.txt` 了解组织结构、开发规则和相关约定
* 源码中的 `doc/YBase.txt` 了解顶级子项目 YBase
* 源码中的 `doc/YFramework.txt` 了解顶级子项目 YFramework
* 源码中的 `doc/YSLib.txt` 了解 YFramework 的次级子项目 YSLib

