# Demo

> DemoCompilation/AndroidDemo/lynx-demo

`LynxDemoActivity.onCreate` 先检查进程级单例 `LynxEnv.inst()`，首次使用时以 `application` 初始化环境。随后用 `setContentView(R.layout.activity_lynx_demo)` 加载原生布局，把创建好的 `LynxView` 加入其中的 `FrameLayout`（`lynx_container`）。此时容器已经就位，计数器内容还要由引擎创建。

下面摘出成功加载路径。示例还捕获 assets 读取时的 `IOException`，提示错误并结束 Activity。

```kotlin
val assetName = "template.js"
val bundle = assets.open(assetName).use { it.readBytes() }
val page = LynxLoadMeta.Builder()
page.setUrl(assetName)
page.setBinaryData(bundle)
lynxView.loadTemplate(page.build())
```

`template.js` 是 Rspeedy 输出的二进制 Lynx 页面包。这里的 `setUrl` 提供页面标识，`setBinaryData` 提供实际内容，所以离线也能打开页面。`readBytes()` 在 Activity 的 `onCreate` 中同步执行，这段主线程 I/O 会计入从打开页面到看见首帧的时间。沿 SDK 向下追，`LynxView.loadTemplate` 委托给 `LynxTemplateRender`，本例的字节数组经 JNI 的 `nativeLoadTemplateByPreParsedData` 进入 C++ 加载流程，随后由引擎解码并执行。

# 概念

## template.js：二进制 Lynx 页面包

这个 demo 把同一个 `js/src/index.jsx` 入口编译成两份脚本，一起封装在 `template.js` 里。解码后可以看到以下内容。

- **主线程脚本（`main-thread-script`，MTS）** 
  以字节码保存。首次打开页面时，它创建计数文字和按钮，填入初值 `0`。后续也由它把更新应用到已有元素。
  - 如果初始值要在运行时计算，MTS 会保留首帧所需的计算逻辑。编译时可以确定“把结果填到哪个文本位置”，具体填什么值，要等页面加载时才知道。
- **后台线程脚本（`background-thread-script`，BTS）** 
  包含组件的 JavaScript 逻辑。点击「加一」时，它执行 `bindtap` 回调，更新 `count` 并把变化发给主线程。
- **页面配置与样式**
  `page-config` 记录页面的运行选项，`css` 保存独立的样式规则。本例通过 JSX 的 `style` 指定样式，因此 `css` 表为空。

> 简单理解：BTS 算出界面要怎么变，MTS 把变化落实到 Element 树上。

# 基本使用

## JSX

JSX 是 JavaScript 的语法扩展，可以在函数里用标签描述界面。

> ReactLynx 用小写的 `<view>`、`<text>` 表示 Lynx 内置元素，用大写开头的 `<Counter />` 引用自己定义的组件。

```jsx
import { root, useState } from '@lynx-js/react';

function CountLabel({ count }) {
  return <text>点击次数：{count}</text>;
}

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <view style="display: flex; flex-direction: column; padding: 24px;">
      <CountLabel count={count} />
      <view style="margin-top: 16px;" bindtap={() => setCount(n => n + 1)}>
        <text>加一</text>
      </view>
    </view>
  );
}

root.render(<Counter />);
```

- **组件与 props**　`Counter` 和 `CountLabel` 都是函数组件，返回的 JSX 描述它们要显示的内容。`root.render(<Counter />)` 把计数器挂载到页面。`<CountLabel count={count} />` 中，左边的 `count` 是传给子组件的属性名，右边的 `{count}` 取父组件当前的值。子组件通过参数 `{ count }` 读取这个只读输入，这类输入统称为 props。
- **状态与点击**　state 是组件自己保存、可随交互变化的数据。`useState(0)` 给计数设初值，并返回当前值 `count` 和更新函数 `setCount`。第一次点「加一」时，`bindtap` 回调里的 `n => n + 1` 根据上一次的值 `0` 算出 `1`。ReactLynx 重新渲染 `Counter`，`CountLabel` 收到新的 prop，页面显示「点击次数：1」。

## useEffect

`useState`、`useEffect` 这类函数称为 Hook，让函数组件可以保存状态、订阅事件或在渲染后执行操作。把 Hook 写在函数组件或自定义 Hook 的顶层，每次渲染都按相同的顺序调用。

```jsx
import { useEffect, useLynxGlobalEventListener, useState } from '@lynx-js/react';

function AndroidMessage() {
  const [message, setMessage] = useState('等待 Android 发来消息');
  useLynxGlobalEventListener('AndroidMessage', setMessage);

  useEffect(() => {
    NativeModules.DemoBridge.postMessage('页面已就绪');
  }, []);

  return <text>{message}</text>;
}
```

### 组件挂载

首次打开页面时，Android 调用 `lynxView.loadTemplate(...)` 加载页面包。页面入口执行 `root.render(...)` 后，ReactLynx 开始渲染组件树。如果 `Counter` 的 JSX 中包含 `<AndroidMessage />`，ReactLynx 就会创建一个 `AndroidMessage` 实例并把它加入树中，这一步叫作该组件的**挂载**。随后它的 effect 在后台线程执行，通过 `DemoBridge` 发送一次「页面已就绪」。

这里的次数按**组件实例**计算。即使点了十次「加一」，或 Android 连续发来十条消息，页面更新时仍沿用原来的 `AndroidMessage` 实例，通知累计还是 **1 次**。如果关闭这个 Activity 再重新打开，旧页面已销毁，新页面会挂载一个新实例，再发送一次，两次打开累计 **2 次**。

同一次页面加载也可以多次挂载子组件。例如父组件写成 `{showMessage && <AndroidMessage />}`，打开开关会挂载消息组件，关闭开关会将它卸载，再打开会挂载一个新实例。这样 `loadTemplate` 只调用了 **1 次**，消息组件的就绪通知却发送了 **2 次**。

### 回调时机

`useEffect` 的第二个参数是依赖数组。回调中用到的 props 和 state 应当列入依赖。

| 写法 | 回调何时执行 |
| --- | --- |
| `useEffect(fn, [])` | 每个新组件实例挂载后执行一次。同一实例后续更新时，回调不会重跑。 |
| `useEffect(fn, [count])` | 首次挂载后执行，之后每当 `count` 变化再执行，适合把最新计数同步给宿主。 |
| `useEffect(fn)` | 首次挂载以及该组件每次重新渲染并提交更新后都执行。 |

如果 effect 启动了定时器，可以在回调末尾写 `return () => clearInterval(timerId)`。返回的是**清理函数**，ReactLynx 会在下次重新执行这个 effect 前调用它，组件从页面移除（卸载）时也会调用它。

## useRef

`useRef(initialValue)` 让组件在多次渲染之间记住一个值。例如，`const hasLogged = useRef(false)` 会得到一个带有 `.current` 属性的对象，初值是 `false`。只要还是同一个组件实例，每次渲染拿到的都是同一个 ref 对象。

假设计数器每次点击都要更新数字，但只在第一次点击时写一条 Logcat 日志。数字用 `useState` 保存，「是否写过日志」用 `useRef` 保存。

```jsx
import { useRef, useState } from '@lynx-js/react';

function Counter() {
  const [count, setCount] = useState(0);
  const hasLogged = useRef(false);

  function handleTap() {
    setCount(previous => previous + 1);
    if (!hasLogged.current) {
      hasLogged.current = true;
      NativeModules.DemoBridge.log('第一次点击加一');
    }
  }

  return (
    <view>
      <text>点击次数：{count}</text>
      <view bindtap={handleTap}><text>加一</text></view>
    </view>
  );
}
```

### useState和useRef的区别

| | `useState` | `useRef` |
| --- | --- | --- |
| 怎样更新 | 调用 `setCount(...)`。当前回调读到的 `count` 仍是本次渲染的值，新值在下一次渲染中可见。 | 直接给 `hasLogged.current` 赋值，在同一个回调里就能读到新值。 |
| 什么时候用 | 值的变化需要显示在界面上，例如计数变化后要更新文字。 | 只需为后续回调保存数据，例如首次点击标记或定时器 ID。修改 `.current` 本身不会触发渲染。 |

**ref 的生命周期取决于它属于哪个组件实例。** 如果要记录「本页是否挂载过计时器」，把标记放在持续挂载的父组件 `Counter` 里，子计时器反复开关都能保留这个记录。若把标记放在子计时器里，每次卸载后再挂载都会得到一个新的 ref。

## 其他常用 Hook

| Hook | 适用场景 |
| --- | --- |
| `useMemo` | 缓存计算结果。例如 `useMemo(() => filterItems(items, keyword), [items, keyword])` 可以在列表和关键词都没变时复用上次的筛选结果。 |
| `useCallback` | 缓存函数引用。例如把点击回调传给用 `memo` 包装的子组件时，只要依赖没变，子组件就能收到同一个函数。 |



# Lynx绘制机制

## 🌟总结

- **首帧显示**
  `loadTemplate` 加载二进制页面包 → 引擎解码 → MTS 根据组件结构和初始数据创建 Element 树 → 布局引擎（Starlight）计算宽高和位置 → Android 端应用布局结果，在系统的绘制遍历中画出页面。
  - Lynx 按标签选择 Android View的实现。
  - MTS 使用已有的初始数据，计算首帧要显示的内容。
  - **测量、布局**：布局引擎根据宿主约束和元素内容，按需计算节点的宽高与位置。
    - Starlight 是 Lynx 用 C++ 实现的跨平台布局引擎。
  - **绘制**：Android View体系发起绘制遍历，Lynx 内置的Android View基于element的视觉样式（style）通过Canvas的各种draw方法绘制内容。
  - **Element和Android View的联系**
    - 创建时，MTS 创建 Element 并保存它的引用。引擎为节点分配标识 `sign`。Android 端的 `LynxUIOwner` 按 `view` 标签创建 `UIView`，记录 `sign → UIView` 的对应关系。`UIView` 持有实际的 Android View。
    - 更新时，MTS 通过 Element 引用写入新背景色。引擎把 `sign` 和样式变化交给 Android 端，`LynxUIOwner` 按 `sign` 找到原来的 `UIView`，更新背景并请求重绘。
- **后台接管**
  BTS 的首次渲染可以和首帧显示并行。两侧渲染实例就绪后，hydration 对齐实例 ID，并按需补上差异。首帧可以先显示，无需等待 hydration 完成。
  - BTS 在首帧主要做两件事：执行组件的首次渲染，为后续交互建立状态。 它会初始化 `useState`、计算初始渲染结果（两侧会重复执行一部分首帧计算），并保存事件回调。这些工作与 MTS 创建 Element 树并行，首帧显示无需等待 BTS。
- **状态绑定**
  - **从状态到 Element**：状态更新时，后台脚本处理状态的set方法，重新算出新值。再把实例 ID、动态位置和新的样式值发给主线程。主线程用 ID 找到模板实例，再按动态位置把样式写到对应的 Element。
  - **从 Element 到 Android View**： 见上

## 主线程先建树，后台接管后续更新

首帧时，MTS 执行渲染逻辑，读取 `Counter` 中 `useState(0)` 的初值，通过引擎的元素接口创建下面这棵树。demo 使用默认的 `ALL_ON_UI` 策略，这棵树可以直接在 Android UI 线程进入排版。与此同时，BTS 建立组件状态并保存点击回调。

两侧首次渲染就绪后，ReactLynx 匹配 BTS 和 MTS 两侧的渲染实例（Snapshot 实例），对齐它们的 ID，并补上首屏差异。这一步叫 hydration。点击「加一」时，BTS 用对齐后的 ID 发送更新，MTS 据此找到已有的 Lynx Element 并修改计数文本。Android View 由平台渲染层更新，BTS 不持有它的引用。

> - 这里的 ID 是 ReactLynx 模板实例的 ID。一个模板实例可以包含多个 Element。
> -  后台通过**模板实例 ID + 动态位置**间接关联 Element。真正的 Element 引用保存在主线程的模板实例里。

```text
scroll-view                  宽、高均为视口的 100%，纵向滚动
└─ view                      白色容器，纵向 flex，padding: 24px
   ├─ text                   “点击次数：0”，font-size: 24px
   └─ view                   绿色按钮区域，绑定 tap，margin-top: 16px
      └─ text                “加一”，font-size: 16px
```

## 树里的五个 Element 由谁承载

> 可以简单理解为**Lynx 为内置 Element 注册了对应的 Android 实现。** 

`Counter` 是一个函数组件，调用结果决定了要创建哪些 Element。Android 侧用 Element 的标签名选择平台实现，用节点标识（`sign`）找到对应实例。以普通文本为例，`LynxUIOwner` 查到 `text` 注册的实现后创建 `UIText`，由它持有一个真正加入 Android 视图树的 `AndroidText`。

| Element | 普通路径下的 Lynx 对象 → Android View | 在示例中的职责 |
| --- | --- | --- |
| `scroll-view` | `UIScrollView → AndroidScrollView` | 占满宿主给定的视口，纵向滚动时改变可见内容 |
| 白色 `view` | `UIView → AndroidView`（一个 `ViewGroup`） | 绘制白色背景，子项的位置由 Lynx 的纵向 Flex 排版决定 |
| 计数 `text` | `UIText → AndroidText` | 把「点击次数：」和当前数字排在同一段文字里，数字复用这个文本载体 |
| 绿色 `view` | `UIView → AndroidView` | 绘制绿色圆角区域，`bindtap` 绑定在这一层，内边距也属于点击区域 |
| 「加一」`text` | `UIText → AndroidText` | 在按钮内绘制白色文字 |

## （TODO）自定义View

## Measure 怎样得到文字和按钮的宽高

Android 的 `FrameLayout` 在测量 `LynxView` 时传入宽高约束（`MeasureSpec`），`scroll-view` 的 `100%` 便有了参照。Lynx 的排版引擎 Starlight 根据可用宽度向文本测量实现询问「点击次数：0」和「加一」各占多大。计数文字的实测高度决定下一项从哪里开始，「加一」的实测宽高再加按钮四周的内边距，决定绿色背景要占多大。

在 Android 的 `LynxView.onMeasure()` 路径上，`LynxUIRenderer.performInnerMeasure()` 按需经 `LynxUIOwner.performMeasure()` 测量子项。常规 `LynxUI.measure()` 用已算出的宽高构造 `EXACTLY` 约束，再调用实体 `View.measure()`。前一次文本测量向排版引擎提供内容需要的空间，后一次 View 测量让 Android 取得排版确定的尺寸。

## Layout 怎样把按钮放到计数文字下方

Starlight 按父子关系计算矩形。在白色容器内，计数文字排在最上方，绿色按钮排在文字下方并留出 `16px` 间距。到了按钮内部，坐标原点随之改变。根据按钮的 `padding: 12px 20px`，在从左到右的布局中，「加一」文本框的左上角距按钮左边 `20px`、距顶边 `12px`。

引擎按节点标识把结果传给 Android。宿主触发 `LynxView.onLayout()` 时，渲染器按需经 `LynxUIOwner.performLayout()` 遍历子项。对于常规实体节点，`LynxUI.handleLayout()` 把矩形交给 `View.layout(left, top, left + width, top + height)`。Flex 规则到这里已经化成了四条边。

## Draw 怎样画出绿色背景和白色文字

Android 发起绘制遍历。白色容器先画自己的背景，再沿子项顺序绘制计数文字和绿色按钮。走到按钮时，先画圆角背景，再画子节点「加一」。在实体容器路径上，`AndroidView.dispatchDraw()` 调用父类的子 View 绘制流程，普通文本由 `AndroidText` 把已经排好行的 `android.text.Layout` 画到 Canvas 上。如果文字被扁平化，`UIGroup` 会在轮到该子项时把 Canvas 交给 `FlattenUIText`。两条路径都能让白字画在绿色背景之上。

# Android 与 Lynx 的通信

## Android 向 Lynx 页面发送事件

1. 页面调用 `useLynxGlobalEventListener("AndroidMessage", listener)` 时，JS 侧的 `GlobalEventEmitter` 把 `listener` 存到 `AndroidMessage` 对应的监听器列表。
2. Android 调用 `lynxView.sendGlobalEvent("AndroidMessage", JavaOnlyArray.of(message))`。SDK 通过 `JSProxy` 和 JNI 进入引擎，让页面的 JS 运行时执行 `GlobalEventEmitter.emit("AndroidMessage", [message])`。
3. `emit` 按事件名查出监听器，把参数展开，执行 `listener(message)`。demo 注册的监听函数是 `setAndroidMessage`，所以收到消息就会更新页面文字。

## Lynx 页面调用 Android 原生模块

1. Android 注册 `DemoBridge` 后，SDK 会在首次需要方法信息时，通过反射找出带 `@LynxMethod` 的方法，缓存方法名和签名。
2. BTS 调用 `NativeModules.DemoBridge.postMessage('页面已就绪')` 时，C++ 引擎按模块名和方法名找到目标，把 JS 字符串转成 Java 字符串，再通过 JNI 调用 Kotlin 的 `DemoBridge.postMessage`。这个方法通过 `runOnUiThread` 把消息交给 Activity，Activity 显示消息并启用原生发送按钮。
3. 如果 JS 传了回调，例如 `getDeviceInfo(callback)`，引擎会记住这个 JS 函数，给 Kotlin 一个 `Callback` 对象。Kotlin 调用 `callback.invoke(info)` 时，引擎根据回调 ID 找回这一次调用传入的函数，把设备信息交给它。
