# 概述

NPL 是 YSLib 提供的语言集合，它在语言规范层次上被设计为可扩展的。

通过派生(derive) 现有的语言（ **NPL 方言**），避免完全重新设计新的语言，来满足需要一些新语言的场合下的需求。被派生的语言是 NPL 的**抽象语言实现**。翻译或执行 NPL 或 NPL 抽象语言实现的程序是 NPL （方言）的**具体语言实现**。具有具体语言实现的方言仍可以派生新的语言作为[领域特定语言](https://en.wikipedia.org/wiki/Domain-specific_language)。

派生领域特定语言的一个其它的例子是 [XML](https://en.wikipedia.org/wiki/XML) 。

# 语法

NPL 的语法基于形式文法上可递归构造的**表达式**，其中的子表达式在此称为**项**。

非正式地， NPL 使用类似 [S 表达式](https://en.wikipedia.org/wiki/S-expression)的基本语法，但不使用二元有序对（和终止符号）而直接支持列表；即表达式直接以是否为括号作为边界，分为**列表表达式**和**非列表表达式**。

正式语法中，项可以是列表或非列表项的**混合表达式**(`composite-expression`)规约列表项中的一部分代替有序对的地位，以要求任意项可被无歧义地进行从左到右的语法分析。

NPL 只要求小括号作为列表表达式的边界。其它替代的括号由派生实现约定。对于适用于多个 NPL 实现的可移植代码，避免使用其它语言中习惯作为代替括号边界的字符表示替代的括号以外的含义，特别地， ISO C++ 文法 `balanced-token` 中的边界字符 `()[]{}` 。

NPL 对标识符的限制较为宽松。 ISO C 和 ISO C++ 的所有标识符都是 NPL 标识符。但派生实现可加以限制。

# 语义

NPL 提供了一些通用的概念但不构成语义规则。语义规则由派生实现约定。

注意这里的约定包括列表项的求值规则。和大多数基于 S 表达式的 [Lisp](https://en.wikipedia.org/wiki/Lisp_%28programming_language%29) 方言中的习惯不同， NPL 方言中括号明确不需要表示应用的含义，这可以减少一些场合（如命令行）需要输入的过多的连续括号。

# 实现

在 YFramework/NPL 提供一些参考具体实现。当前 YFramework 主要使用抽象实现 NPLA 的具体实现 NPLA1 ，在这个基础上用于不同的目的，如[程序配置](../Tutorial/Configuration.zh-CN.md)、[动态加载的 GUI](../Tutorial/GUI.zh-CN.md) 等。

这些实现基于模块 YSLib::Core::ValueNode 提供的数据结构，可以方便地修改和组合语法和语义节点的内容。

## 当前实现

当前派生实现的 NPLA1 由 YFramework 提供 API 。其中包括 REPL (read-eval-print loop) 的解释实现。外部文件的形式的 NPLA1 脚本可被基于这些 API 实现的 [stage 1 SHBuild](SHBuild.zh-CN.md) 调用并用于 YFramework 的构建。

**由 YFramework 对外部编码的假设， NPLA1 实现加载的文件流的剩余内容的编码视为 UTF-8 ；同时支持 CR+LF 或 LF 为换行符。

# 进一步阅读

关于 NPL 语言及当前使用的实现的规格，参照 YSLib 项目文档 `doc/NPL.txt` 。

