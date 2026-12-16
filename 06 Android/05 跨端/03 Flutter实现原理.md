# Demo

沿用 Lynx 示例里的计数器。打开页面时显示「点击次数：0」，点一次「加一」，数字变成 `1`。用 `flutter create flutter_counter` 创建工程，将下面的代码保存为 `lib/main.dart`。连接 Android 设备，在工程目录执行 `flutter run` 即可观察。[对应的 Lynx 示例](<./02 Lynx实现原理.md>)

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MaterialApp(home: CounterPage()));

class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text('点击次数：$_count'),
            const SizedBox(height: 16),
            FilledButton(
              onPressed: () {
                setState(() {
                  _count++;
                });
              },
              child: const Text('加一'),
            ),
          ],
        ),
      ),
    );
  }
}
```

Android 工程里的 `MainActivity` 默认继承 `FlutterActivity`。以新建引擎的启动方式为例，宿主把 Android 侧的 `FlutterView` 接到 `FlutterEngine`，引擎运行 Dart 入口 `main()`。`runApp` 把根 Widget 交给框架，框架随即开始构建页面。等引擎把第一帧画到宿主提供的表面，用户才看见计数器。[FlutterActivity](https://api.flutter.dev/javadoc/io/flutter/embedding/android/FlutterActivity.html) · [FlutterView](https://api.flutter.dev/javadoc/io/flutter/embedding/android/FlutterView.html)

# 概念

## Android 和 iOS 复用了哪部分

把这个工程切换到 iOS，`CounterPage` 的 Dart 代码可以原样使用。**Flutter Framework** 提供 `FilledButton` 的交互、`Column` 的布局和状态更新规则。**Flutter Engine** 提供 Dart 运行环境、文字排版和光栅化能力。**平台嵌入层（Embedder）** 把它们接到操作系统。Android 由 `FlutterActivity` 和 `FlutterView` 对接窗口与触摸事件，iOS 则由 `FlutterViewController` 等宿主对象承担这项工作。移动端 debug 构建支持 JIT 和热重载，release 构建将 Dart 代码提前编译（AOT）为目标架构的机器码。[Flutter 架构分层](https://docs.flutter.dev/resources/architectural-overview#architectural-layers) · [构建模式](https://docs.flutter.dev/testing/build-modes)

## Widget、Element 和 RenderObject 各自保存什么

| 对象 | 计数器里有什么 | 点击后发生什么 |
| --- | --- | --- |
| Widget | `Text('点击次数：0')` 是一份不可变配置，描述这次构建要显示的文字 | `build` 用新的计数值创建 `Text('点击次数：1')` |
| Element | 记录一个 Widget 在树中的位置和当前配置。`CounterPage` 对应的 `StatefulElement` 持有 `_CounterPageState` | 同一位置的 `Text` 类型和 key 都匹配，原 Element 可以接收新配置。计数值继续保存在页面原有的 State 中 |
| RenderObject | 保存布局和绘制所需的数据。`Column` 创建 `RenderFlex`，计数文字最终交给 `RenderParagraph` 排版和绘制 | 已有的 `RenderParagraph` 收到新文本，重新排版时使用它计算尺寸 |

跟着一行文字看最直观。`Text.build` 在这个页面里生成 `RichText`，对应的 `RenderObjectElement` 首次挂载时通过 `RichText.createRenderObject` 创建 `RenderParagraph`。以后文字变化，`RichText.updateRenderObject` 就能把新内容写回同一个对象。像 `CounterPage`、`Text` 这样的组合组件都有自己的 Element，可以继续构建子组件，直到遇到负责创建 RenderObject 的 Widget。因此三棵树的节点数量可以不同。[从 Widget 到 Element](https://docs.flutter.dev/resources/architectural-overview#build-from-widget-to-element) · [RichText.updateRenderObject](https://api.flutter.dev/flutter/widgets/RichText/updateRenderObject.html)

# Flutter 绘制机制

## 🌟总结

Flutter 的跨端原理是：Android 和 iOS 各自提供宿主，页面的状态、布局和绘制逻辑共用同一套 Dart 代码，再由 Flutter 引擎把画面输出到屏幕。

拿前面的「加一」计数器来说，可以顺着四步理解：

1. **宿主提供显示区域。** 在 Android 上，`FlutterActivity` 承载 `FlutterView`。Android 决定这块区域有多大，并把触摸事件交给 Flutter。页面里的文字和按钮共用这块渲染表面。
2. **Flutter 建树，把描述变成界面。** `Widget` 描述当前要显示什么，`Element` 记录组件在树中的位置并关联状态，`RenderObject` 负责具体的布局和绘制。例如，`Text('点击次数：0')` 最终由 `RenderParagraph` 排版和绘制。
3. **Flutter 布局，引擎出图。** 父节点向下传尺寸约束，子节点向上报尺寸，父节点决定子节点的位置。框架按这些位置记录绘制指令、组织图层，引擎再把场景光栅化为像素，交给系统合成显示。
4. **状态变化驱动下一帧。** 点击「加一」后，Flutter 识别手势并执行 `onPressed`。`setState` 的回调把计数改为 `1`，框架标记对应的 `Element` 需要重新构建。下一帧复用已有节点，更新文字，按需重新布局和绘制。

和前面 Lynx 的例子对照，最直观的是**同一行文字由谁来画**：Lynx 示例的普通文本走 Android View 的绘制流程，Flutter 的普通 `Text` 则在 Flutter 自己的渲染树里画出来。至于动态下发，那取决于代码如何交付。标准 Flutter 移动发布版会把 Dart 页面和交互逻辑提前编译，随 App 发布。

## Layout 怎样把按钮放在计数文字下方

只看 `Scaffold.body` 内与布局有关的节点，首帧结构如下。这里列的是 Widget，括号里给出关键的渲染对象。

```text
Center                         在可用区域内居中放置整列
└─ Column（RenderFlex）         按子项总高度收紧，沿纵向排列
   ├─ Text → RichText           RenderParagraph 排版「点击次数：0」
   ├─ SizedBox                  占 16 个逻辑像素的高度
   └─ FilledButton              按钮内部包含「加一」文字和点击区域
```

在 Flutter 的盒布局中，**父节点向下传约束，子节点向上报尺寸，父节点决定子节点的位置**。Android 宿主把视口大小和像素密度传给 Flutter，框架在逻辑像素坐标系中布局。`Center` 允许 `Column` 小于整个页面。列里的三个子项都没有设置 flex，`RenderFlex` 在可用宽度内让它们各自确定高度。计数文字由 `RenderParagraph` 调用 `TextPainter` 排版，按钮的高度则受文字、内边距和最小尺寸等约束影响。[BoxConstraints](https://api.flutter.dev/flutter/rendering/BoxConstraints-class.html) · [Column 的布局算法](https://api.flutter.dev/flutter/widgets/Column-class.html#layout-algorithm)

假设计数文字排版后的高度为 `h`。在空间充足时，以列顶部为原点，第一行从 `y = 0` 开始，按钮占用的布局区域从 `y = h + 16` 开始。`mainAxisSize: MainAxisSize.min` 让列按三个子项的总高度取值，`Center` 再把这一整列放到页面中央。

## Paint 怎样把文字和按钮变成像素

布局结束时，框架知道文字占多大、按钮放在哪。进入 paint 阶段，`RenderParagraph` 通过 `TextPainter.paint` 将排好的段落画到 Canvas 的指定位置。按钮内部的渲染对象绘制 Material 背景和「加一」字样。绘制命令记录在图层中，多个 RenderObject 可以画入同一层。[TextPainter](https://api.flutter.dev/flutter/painting/TextPainter-class.html) · [帧的构建与绘制阶段](https://api.flutter.dev/flutter/widgets/WidgetsBinding/drawFrame.html)

根渲染对象 `RenderView` 把图层树合成为 `Scene`，通过 Dart 的 `FlutterView.render` 提交给引擎。以使用 Impeller 的设备为例，光栅化阶段通过图形 API 把场景转换成像素，输出到 Android 宿主的渲染表面，最后由系统合成显示。回看 Lynx 示例，普通文本由 `AndroidText` 在 Android View 的绘制遍历中画出。同一行计数文字在 Flutter 中由 `RenderParagraph` 画入 Flutter 的场景。[RenderView.compositeFrame](https://api.flutter.dev/flutter/rendering/RenderView/compositeFrame.html) · [Impeller](https://docs.flutter.dev/perf/impeller)

## 点一次「加一」，哪些对象会更新

1. 手指按下时，Android 的 `MotionEvent` 经 `FlutterView` 和引擎转成 Flutter 指针事件。框架用布局得到的边界做命中测试，找到按钮所在的路径。手指抬起、点击手势识别成功后，按钮触发 `onPressed`。[手势识别](https://docs.flutter.dev/ui/interactivity/gestures)
2. `setState` 同步执行回调，`_count` 当场从 `0` 变成 `1`，随后调用页面 Element 的 `markNeedsBuild`。此时如果读取 `_count` 会得到 `1`，屏幕上的数字要等后续帧提交才会改变。[State.setState](https://api.flutter.dev/flutter/widgets/State/setState.html)
3. 下一次构建时，`_CounterPageState.build` 再次执行。框架在原位置比较新旧 Widget 的 `runtimeType` 和 `key`。两次的计数文字都是未指定 key 的 `Text`，框架便沿用原 Element。更新传到 `RichText` 时，已有 `RenderParagraph` 收到「点击次数：1」。旁边的 `const SizedBox(height: 16)` 甚至可以直接复用同一份 Widget 配置。[Widget.canUpdate](https://api.flutter.dev/flutter/widgets/Widget/canUpdate.html)
4. 文本内容改变会让段落请求重新布局。连续点到 `9 → 10` 时，多出的一位可能使段落变宽。如果宽度受限而换行，段落还会变高，按钮的位置也会随布局调整。实际重绘范围由绘制边界等因素决定，按钮的按压反馈也可能产生自己的绘制帧。[RenderParagraph.text](https://api.flutter.dev/flutter/rendering/RenderParagraph/text.html)

# Android 与 Flutter 的通信

## Flutter 怎样读取 Android 的系统版本

要让计数器在长按「加一」时读取 Android API 级别，可以使用 `MethodChannel`。Dart 侧导入 `package:flutter/services.dart`，在文件顶层声明通道，再给示例中的 `FilledButton` 增加 `onLongPress` 参数。

```dart
const counterChannel = MethodChannel('example.counter/device');
```

```dart
onLongPress: () async {
  final sdk = await counterChannel.invokeMethod<int>('getSdkInt');
  if (!context.mounted) return;
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(content: Text('Android API $sdk')),
  );
},
```

Android 侧在 `MainActivity.kt` 中保留工程原有的 `package` 声明，添加下面的导入和 Activity 实现。

```kotlin
import android.os.Build
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.MethodChannel

class MainActivity : FlutterActivity() {
    private lateinit var counterChannel: MethodChannel

    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)
        counterChannel = MethodChannel(
            flutterEngine.dartExecutor.binaryMessenger,
            "example.counter/device"
        )
        counterChannel.setMethodCallHandler { call, result ->
            when (call.method) {
                "getSdkInt" -> result.success(Build.VERSION.SDK_INT)
                else -> result.notImplemented()
            }
        }
    }
}
```

重新构建并启动 Android 应用后，长按会显示设备的 API 级别。两端按同一通道名收发消息。`MethodChannel` 的编解码器把方法名和参数编码为二进制消息，`BinaryMessenger` 负责传递。Android 端解码得到 `MethodCall`，交给上面的 Kotlin 回调。`result.success` 把整数作为回复发回，Dart 端的 `Future` 随之完成。[平台通道](https://docs.flutter.dev/platform-integration/platform-channels) · [MethodChannel.invokeMethod](https://api.flutter.dev/flutter/services/MethodChannel/invokeMethod.html)

## Android 怎样让 Flutter 计数归零

假设把计数器嵌入已有 Android 页面，工具栏有一个原生「归零」按钮。此时请求由 Android 发起。沿用上面的通道，在 `_CounterPageState` 中注册接收方法，并在页面销毁时解除注册。

```dart
@override
void initState() {
  super.initState();
  counterChannel.setMethodCallHandler((call) async {
    if (call.method != 'reset') throw MissingPluginException();
    setState(() {
      _count = 0;
    });
  });
}

@override
void dispose() {
  counterChannel.setMethodCallHandler(null);
  super.dispose();
}
```

等页面挂载并完成注册，原生按钮的点击回调执行 `counterChannel.invokeMethod("reset", null)`。这次由 Android 主动发出调用。Dart 收到 `reset` 后修改同一个 `_count`，接下来走的就是「加一」时的构建、布局和绘制流程。[Android MethodChannel](https://api.flutter.dev/javadoc/io/flutter/plugin/common/MethodChannel.html) · [Dart 方法监听](https://api.flutter.dev/flutter/services/MethodChannel/setMethodCallHandler.html)
