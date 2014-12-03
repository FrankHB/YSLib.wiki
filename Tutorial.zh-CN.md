# 准备

在开始教程前，掌握以下知识：

* [入门](GettingStarted.zh-CN.md)

并对以下内容有基本了解：

* [开发说明](Development.zh-CN.md)

# 基础约定

## 关于头文件的补充说明

在[入门](GettingStarted.zh-CN.md) 中解释了头文件宏的基础使用。

公开的头文件宏的命名是模块路径的直接应用：替换 `::` 为 `_` ，加上前缀 `YFM_` 或 `YFM_平台名` 。

这些宏名直接定义在各个 `include` 目录的 `YModules.h` 中。而头文件 `<ysbuild.h>` 则包含了一系列的 `YModules.h` 和其它模块的头文件，因此可以直接包含它来简化使用。

## 命名空间

YSLib 中不同的次级子项目引入不同的命名空间。

关于每个顶级子项目下不同的命名空间参见 `doc/YBase.txt` 和 `doc/YFramework.txt` 以及 Doxygen 生成的文档。 

**在以下讨论中，若没有特别说明，所有非宏名的标识符都在 `namespace YSLib` 中。**

注意避免命名空间使用冲突。除非是在一个很有限的块作用域内，一般而言， `using namespace std;` 总是不被推荐的，但 `using namespace YSLib;` 在**非头文件**中则是被允许的。

在 YSLib 的头文件中，无论是 `using` 声明还是 `using` 指令或是命名空间别名，都是经过**慎重考虑**的，特别是为了实现平台中立的兼容。

* 如 YCLib::Mutex 模块支持标准库的对应接口，即使语言的实现如 libstdc++ 在单线程平台上不提供支持，也通过回退到 YBase::PseudoMutex 而允许不改动用户代码并直接保证空行为。允许不改动用户代码的性质可通过 `using namespace platform::Concurrency` 实现。
 
所有其它不经意的在头文件中使用都应被避免。

# YSLib 应用程序基本模型

## 程序的启动、运行和终止

启动一个应用一般可以分为两个部分：创建内容；让内容被显示。 YSLib 对此提供了整体性的便利解决方案。以下说明以典型的 GUI 程序为例（非 GUI 程序实际上不必要使用特别的支持）。

Helper::GUIApplication 模块提供的 `GUIApplication` 类的单例对象初始化中集成了 GUI 程序必要的初始化。之后，可以部署必要的操作，例如决定哪些内容被初始地呈现。程序通过 Helper::GUIApplication 提供的函数 `Execute` 调用被封装的**消息循环(message loop)** ，接受用户输入并按需响应。最后，当特定条件被满足时，退出 `Execute` 函数，程序结束。

## 消息循环、消息和消息队列

消息循环，或称**事件循环(event loop)** ，是交互式应用的典型实现方式。程序通过处理(handling) 不同的**消息(message)** 完成期望的行为。除了少数特殊消息（例如表示“退出”以结束程序的消息），消息循环自身通常不能决定如何处理一个消息，因此需要**分发(dispatching)** 到用户提供程序中。

基本的消息循环的是一个**轮询(polling)** 操作，一次循环尝试确定一个需要被处理的消息。所有被处理的消息储存于**消息队列(message queue)** 内。当消息循环从消息队列取得消息时，通常即在队列中删除此消息。适当的操作产生消息发送至消息队列内以待处理。这种机制能让消息之间具有一定的顺序保证。但要注意，为了满足调度的需要，此处的队列并不一定需要是严格先进先出的。 YSLib 使用模块 YSLib::Core::YMessage 提供的 `Messaging::Message` 类表示消息， `Messaging::MessageQueue` 类表示支持优先级的消息队列。

当没有消息需要被处理时即进入**空闲(idle)** 状态，库需要保证消息循环不被立刻终止，可以采取如下操作：

* 发送特定的空闲消息并立即处理。
* 当可能有其它机制发送消息至消息队列时，放弃处理器资源以便节约能源或（在多任务环境中）使其它程序被调度，预定等待一定时间后再次轮询。
* 结合以上操作。

交互式程序中，用户动作和其它外部输入可以被抽象为一个消息。输入消息包含必要的状态数据。用户程序指定此处的响应逻辑，更新特定应用的状态，绘制屏幕图形等。由于一个 GUI 程序在此需要完成的任务具有典型性，可以在更高层次上加以抽象，不一定需要直接控制消息循环。但了解消息循环仍然是必要的。

## Shell

YSLib 提供称为 Shell 的抽象使交互式程序易于被分隔为不同的实现。每个 Shell 类可以通过覆盖的虚函数 OnGotMessage 提供响应不同的消息一整套逻辑。

# YSLib GUI 应用概述

## Shell 和 GUIState

Helper::GUIShell 模块提供的类 `Shells::GUIShell` 是专用于不同平台 GUI 程序处理的 shell ，它隐藏了控制和响应 GUI 需要处理的具体消息，使用户输入被分发到更高级的 `UI::GUIState` 类的对象中。

GUIState 是模块 YSLib::UI::YGUI 提供的平台中立的 GUI 公共逻辑处理的实现。默认 GUIState 对象预先构造的**单态(monostate)** 对象，即被全局共享，可以储存和 GUI 相关的公共状态。

通过 YSLib::UI::YGUI 提供的函数 `UI::FetchGUIState` 取得取默认图形用户界面公共状态：

```
using namespace UI;
auto& state(FetchGUIState());
```

## 事件(event) 和部件(widget)

`UI::GUIState` 的成员函数被 `Shells::GUIShell` 直接或间接调用以按需构造不同的**事件** 。和消息不同，事件默认总是被同步处理的。不同的事件使用不同的枚举标识，携带特定类型的**事件参数(event argument)** 对象，最终由**部件**负责响应。

部件同时是 GUI 的可见元素抽象，它具有一系列基本的可视化属性，例如位置和大小。其它一些状态决定它如何被绘制以及和其它部件的关系或者具有用户程序关心的数据。 YSLib 中的部件实现模块 YSLib::UI::YWidget 提供的 `UI::IWidget` 接口以及作为基类的 `UI::Widget` ，通过处理 `UI::Paint` 事件使其被绘制。

基本的部件只能处理 `UI::Paint` 标识的绘制事件，可以处理其它事件（例如直接响应表示用户输入的事件）的部件称为**控件(control)** 。模块 YSLib::UI::YControl 提供了控件的基类 `UI::Control` 。其它大部分部件派生于这个类以提供不同的功能。

一般意义的事件由模块 YSLib::Core::YEvent 提供的 `GEvent` 类模板提供，本质上是可以容纳回调函数的对象。 YSLib 事件提供多播支持，即 `GEvent` 中可以有多个回调函数，在触发事件时依优先级和插入顺序调用这些回调函数。 `GEvent` 支持的回调通过**事件处理器(event handler)** `GHEvent` 类模板提供，除限定返回类型 `void` 外，使用方式基本兼容于 `std::function` （提供 ISO C++ 定义的**可调用对象(callable object)** 作为回调），此外提供两个方面的增强：

* 可比较相等。这意味着 `GEvent` 不需要保存特定的引用即可支持查询或移除特定回调（若可调用对象自身支持 `==` 则通过 `==` 操作定义结果，否则总是认为同类型可调用对象都相等）。
* 通过 YBase 库模块 YStandardEx::Functional 的 `ystdex::make_expanded` 模板提供允许比事件处理器提供模板更少参数的可调用对象的支持，允许省略在右边的若干参数。缺乏此支持时，一个可调用对象的函数形参即使未被使用，仍然需要出现在声明的参数列表中，带来一些不便。

另外， GEvent 会忽略空的回调抛出的 `std::bad_function_call` 异常。

用户通过给事件提供不同的可调用对象作为回调。这些回调实现了应用程序特定的逻辑。此外，调整部件的特定属性即可以基本完成一个 GUI 应用。

模块 YSLib::UI::YWidgetEvent 提供了 UI::VisualEvent 枚举标识默认支持的 GUI 事件，其中不同的枚举项表示不同的 GUI 事件，可能对应不同的事件参数类型。默认支持的事件参数类型都是类类型的右值引用类型，但和标准库的右值引用参数类型不同，约定被转移后状态可预测。

从一个控件取得一个指定事件标识的的事件左值，可以使用 YSLib::UI::YControl 提供的函数模板 `UI::FetchEvent` 。可以直接在取得的事件上进行操作，所以不必要直接声明一个变量。

```
using namespace UI;
Control ctl(Drawing::Size(80, 20)); // 创建一个 Control 类型的控件 ctl ，初始大小为 (80, 20) 。
auto& paint_event(FetchEvent<Paint>(ctl)); // 取 ctl 的 UI::Paint 事件，通常是不必要的。

// 使用 lambda 表达式添加回调是简便的做法：
FetchEvent<Click>(ctl) += [](CursorEventArgs&&){
	std::cout << "Control clicked!" << std::endl; 
};
FetchEvent<Click>(ctl) += []{ // 得力于 GHEvent 允许省略参数的特性，这里可以省略没有用到的形式参数。
	std::cout << "Control clicked again!" << std::endl; 
};
```

当 ctl 被点击时，上面 `UI::Click` 事件上添加的两个回调会被依次执行，在标准输出上输出两行字符串。

## 视图、容器和顶层窗口(top level window)

部件的视图属性包括**位置**和**大小**等。
上例中通过指定 `Drawing::Size` 对象表示部件初始化时的大小。这个类型和下面涉及的位置以及边界类型都由模块 YSLib::Core::YGDIBase 提供，头文件默认已经被包含在 GUI 中所以不需要显式包含。事实上，也可以通过 直接指定 `Drawing::Rect` 类型的矩形的**边界**：

```
Control ctl2(Drawing::Rect(10, 20, 40, 20)); // 位置为 (10, 20) ，大小为 (40, 20) 。
Control ctl3({10, 20, 40, 20}); // 同上。
```

位置由二维的点 `Drawing::Point` 类型表示，具有平面直接坐标系的两个分量。一个 Drawing::Rect 对象可以直接通过位置和大小构造：

```
Drawing::Rect r1(Drawing::Point(10, 20), Drawing::Size(40, 50));
Drawing::Rect r2({10, 20}, {40, 50}); // 同上。
Drawing::Rect r3(10, 20, 40, 50); // 同上。
Drawing::Rect r4{10, 20, 40, 50}; // 同上。
```

出于动态加载部件的需要， YSLib 提供的部件总是可以通过一个 Rect 值构造以及默认构造（相当于 Rect 为空），因此不限于 `UI::Control` 使用。
 
注意到上面并没有明确位置是相对于哪个坐标系的。事实上，创建部件以后，并没有直接指定部件应在哪被显示，所以这里的位置本身只具有相对意义。

YSLib 提供了单一的**视图树**结构作为显示视图的抽象。通过指定部件所在的**容器**限定显示的范围。容器自身是一个部件，可以嵌套在另外的部件中。容器中的部件（**子部件**）的位置使用容器部件的边界的左上角作为原点，即位置表示子部件的边界的左上角相对于容器的边界的左上角。这样的结构典型地构成一颗树，只有作为树根的**顶层部件**没有容器。

容器通过 `UI::IWdiget` 提供一般的迭代遍历支持。不是所有容器都支持动态添加子部件。模块 YSLib::UI::YPanel 提供一般的面板容器 `UI::Panel` 支持这个特性：

```
using namespace UI;
using namespace Drawing;
Panel pnl(Size(200, 100));
Control ctl({10, 20, 100, 40});

pnl += ctl; // ctl 作为 pnl 的子部件，在 pnl 左上角的位置 (10, 20) 显示。

```

部件最终需要通过顶层部件的 `UI::Paint` 事件被显示。在独立实现中，顶层部件一般是模块 YSLib::UI::YDesktop 提供的 `UI::Desktop` 。在宿主实现中，由于需要和宿主环境的 GUI 集成，使用不同的接口。在一个有桌面环境的宿主平台中，这样的顶层部件一般称为**顶层窗口**。

Helper 模块对顶层窗口提供了和平台相关的实现。通过模块 Helper::HostedUI 提供的函数 Host::ShowTopLevel 使一个部件成为一个顶层窗口。

```
using namespace UI;
Control ctl(Size(200, 100));

Host::ShowTopLevel(ctl);
```

对 Windows ， `Host::ShowTopLevel` 支持更多的样式和扩展样式参数调整宿主窗口。具体使用详见 [MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/ms632680(v=vs.85).aspx) 。当调用 `Host::ShowTopLevel` 时，会自动创建具有独立线程和（ Win32 意义上的）消息循环 Windows 窗口，这个过程可能发生阻塞。

## 常用部件

`UI` 命名空间下除了 `Widget` 、 `Control` 、 `Panel` 和 `YDesktop` 几类直接作为框架必要类型的部件外，还有更多提供不同实用功能的部件。

注意，非控件的部件不能取 `UI::Paint` 外的事件，否则会抛出异常。

### UI::Label

这是显示文本标签的部件。

简单的用法是创建部件后，修改 `Text` 属性。它接受的是模块 YSLib::Core::YString 提供的 `String` 类型的 UCS-2 字符串，可以直接通过 `std::u16string` 或 `const char16_t*` 等构造。因此内建的 `u` 前缀的字面量可以直接用于赋值 `Text` 。 YSLib 中 GUI 的其它部分也使用这样的字符串。

### UI::Button

按钮控件。

类似 `UI::Label` 可以显示文本，但它是一个控件，可以点击并添加 `UI::Click` 事件回调。

## 小结

通过以上讨论，读者可以回顾[入门](GettingStarted.zh-CN.md)中的示例，分析其中的各个部分的具体意义。

在这个基础上，参阅 Doxygen 文档查找 `UI` 命名空间下的其它 API 以开发自己的 GUI 应用。

