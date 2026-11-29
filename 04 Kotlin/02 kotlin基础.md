# by

## by 的作用

`by` 是 Kotlin 的软关键字，用于声明委托：把某项工作交给另一个对象完成，由编译器生成相应的转发代码。

它主要有两种用法：

| 用法 | 示例 | 委托的内容 |
| --- | --- | --- |
| 类委托，也常称为接口委托 | `class Wrapper(d: Printer) : Printer by d` | 接口成员的实现 |
| 属性委托 | `val title: String by lazy { "首页" }` | 属性的读取，以及可变属性的写入 |

## 类委托

### 把接口实现交给已有对象

假设已有一个打印接口及其实现：

```kotlin
interface Printer {
    fun print(message: String)
    fun printTwice(message: String)
}

class ConsolePrinter : Printer {
    override fun print(message: String) {
        println(message)
    }

    override fun printTwice(message: String) {
        print(message)
        print(message)
    }
}

class PrinterWrapper(delegate: Printer) : Printer by delegate

fun main() {
    val printer = PrinterWrapper(ConsolePrinter())
    printer.print("你好，Kotlin")
}
```

`PrinterWrapper` 实现了 `Printer`，接口调用转发给传入的 `delegate`。上面的包装类可以近似理解为手写以下代码：

```kotlin
class PrinterWrapper(private val delegate: Printer) : Printer {
    override fun print(message: String) {
        delegate.print(message)
    }

    override fun printTwice(message: String) {
        delegate.printTwice(message)
    }
}
```

`by` 省去了重复的转发方法。这种语法委托的是接口实现；包装类与委托对象是两个对象，包装类不需要继承 `ConsolePrinter`。接口属性也可以参与委托。

### 可以覆盖部分成员

包装类可以显式实现某个成员，其余成员继续委托。沿用上面的 `Printer` 和 `ConsolePrinter`：

```kotlin
class TaggedPrinter(private val delegate: Printer) : Printer by delegate {
    override fun print(message: String) {
        delegate.print("[提示] $message")
    }
}

fun main() {
    val printer = TaggedPrinter(ConsolePrinter())
    printer.print("开始")       // 输出：[提示] 开始
    printer.printTwice("继续")  // 输出两行“继续”，都没有前缀
}
```

第二次调用的路径是：

```text
TaggedPrinter.printTwice("继续")
    → ConsolePrinter.printTwice("继续")
        → ConsolePrinter.print("继续")，执行两次
```

委托对象内部的 `this` 仍是它自己，所以内部调用不会自动回到包装类的 `print()`。如果希望 `printTwice()` 也添加前缀，需要在 `TaggedPrinter` 中覆盖它，并调用包装类自己的 `print()`。这是使用委托实现装饰器时需要留意的行为。

## 属性委托

### 把属性读写交给委托对象

属性委托的形式为：

```kotlin
val 属性名: 属性类型 by 委托表达式
var 属性名: 属性类型 by 委托表达式
```

- 读取属性时，调用委托的 `operator fun getValue(...)`。
- 为 `var` 属性赋值时，调用委托的 `operator fun setValue(...)`。
- `val` 只需要读取能力，`var` 还需要写入能力。

委托类不必实现特定接口，只要提供符合约定的 `operator` 函数即可；这些函数也可以是扩展函数。

### 自定义一个去除首尾空白的委托

```kotlin
import kotlin.reflect.KProperty

class TrimmedText(initialValue: String) {
    private var storedValue = initialValue.trim()

    operator fun getValue(thisRef: Any?, property: KProperty<*>): String {
        return storedValue
    }

    operator fun setValue(thisRef: Any?, property: KProperty<*>, value: String) {
        storedValue = value.trim()
    }
}

class Profile {
    var nickname: String by TrimmedText("游客")
}

fun main() {
    val profile = Profile()
    println(profile.nickname)  // 游客

    profile.nickname = "  小明  "
    println(profile.nickname)  // 小明
}
```

参数含义如下：

| 参数 | 含义 | 本例中的值 |
| --- | --- | --- |
| `thisRef` | 对普通成员属性而言，是属性所属的对象 | 当前 `Profile` 实例 |
| `property` | 属性的元信息，可以读取 `property.name` | 描述 `nickname` 的对象 |
| `value` | 本次准备写入的值，仅用于 `setValue` | `"  小明  "` |

普通顶层属性和局部属性传入的 `thisRef` 为 `null`；扩展属性通常传入扩展接收者。上例不需要对象和属性信息，因此没有使用这两个参数。

可以把上例中的读写过程理解为：

```text
创建 Profile → 创建 TrimmedText 委托对象
读取 nickname → 委托对象.getValue(...) → 返回 storedValue
写入 nickname → 委托对象.setValue(...) → 处理并保存新值
```

一般情况下，编译器会保存委托对象并生成访问器；部分场景会优化掉额外字段。以上是语义示意，不代表所有委托都生成完全相同的字节码。

### by与等号的区别

```kotlin
val delegateObject = TrimmedText("  首页  ")
val title: String by delegateObject
```

这里 `delegateObject` 的类型是 `TrimmedText`，而 `title` 的类型是 `String`。`=` 把表达式结果用于初始化属性；`by` 把属性访问交给委托。

另一个常见对比是：

```kotlin
val lazyObject = lazy { "首页" }  // 类型是 Lazy<String>
val title by lazy { "首页" }     // 类型是 String

fun main() {
    println(lazyObject.value)  // 通过 Lazy 对象读取结果
    println(title)             // 通过委托属性读取结果
}
```

两处 `lazy { ... }` 都创建延迟计算的容器。使用 `by` 后，编译器通过委托完成取值，因此使用方无需手动写 `.value`。

## 常用属性委托

### lazy：首次读取时计算并缓存

```kotlin
class Screen {
    val title: String by lazy {
        println("计算标题")
        "首页"
    }
}

fun main() {
    val screen = Screen()   // 此时不执行初始化 lambda
    println(screen.title)  // 先输出“计算标题”，再输出“首页”
    println(screen.title)  // 只输出“首页”
}
```

创建 `Screen` 时建立委托，第一次读取 `title` 时才执行 lambda，成功后缓存结果。标准库 `lazy` 只提供读取委托，不能直接用于 `var`，应使用 `val`；它不会自动切换到后台线程。初始化若抛出异常，下一次访问会再次尝试，不能把“缓存一次成功结果”理解为“lambda 在任何情况下都只执行一次”。

在 JVM 上，线程模式的差异如下：

| 模式 | 初始化行为 | 使用条件 |
| --- | --- | --- |
| `SYNCHRONIZED` | 默认模式，用锁协调初始化，并保证结果对其他线程可见 | 可能被多个线程访问 |
| `PUBLICATION` | 并发首次访问时，lambda 可能执行多次，最终采用并共享一个结果 | 能接受重复计算及其副作用 |
| `NONE` | 不提供初始化和访问的线程安全保证 | 确定只有一个线程访问 |

例如，确定只在同一线程访问时，可以写 `val title by lazy(LazyThreadSafetyMode.NONE) { "首页" }`。这些模式控制的是初始化与结果发布；返回一个可变集合后，集合的后续读写仍需要自行处理并发。

### observable：赋值后通知

```kotlin
import kotlin.properties.Delegates

class LoginState {
    var status: String by Delegates.observable("未登录") { property, old, new ->
        println("${property.name}: $old -> $new")
    }
}

fun main() {
    val state = LoginState()
    state.status = "已登录"  // status: 未登录 -> 已登录
    state.status = "已登录"  // status: 已登录 -> 已登录
}
```

回调发生在赋值之后，此时属性已经是新值。初始值不会触发回调，之后即使重复赋相同值也会通知；如果只关心值不同的情况，需要自行比较 `old` 和 `new`。

### vetoable：赋值前判断是否接受

```kotlin
import kotlin.properties.Delegates

class DownloadState {
    var progress: Int by Delegates.vetoable(0) { _, _, new ->
        new in 0..100
    }
}

fun main() {
    val state = DownloadState()
    state.progress = 60
    state.progress = 120
    println(state.progress)  // 60，非法值被拒绝
}
```

回调发生在赋值之前，返回 `true` 接受新值，返回 `false` 保留旧值。`observable` 适合记录变化，`vetoable` 适合校验写入；它们都不会自动把回调调度到其他线程。
