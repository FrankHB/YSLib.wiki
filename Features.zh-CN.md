# 结构和特性

## YBase ：YFramework 基础库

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

## YFramework ： YFramework 框架库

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
     * YFile\_(Text) ：文本文件抽象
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

## YReader ：示例

 * ShlExplorer ：文件列表浏览
 * 控件测试：按钮点击、窗口拖曳、 FPS （伪）显示等
 * Shell 切换
 * ShlReader ：文本浏览
   * 读取并显示文本文件的内容
   * 随机跳转
   * 书签设置、读取和保存
 * HexBrowser：十六进制浏览

