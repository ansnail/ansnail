# ansnail · 学术主页

我在 GitHub 上分享 Android 界面开发项目。做这些组件时，我关心三个具体问题：一组控件怎样共用视觉样式，页面怎样统一处理加载失败和重试，以及同一份设计稿怎样适配不同尺寸的屏幕。

## 代表项目

### [SuperFamily](https://github.com/ansnail/SuperFamily) · Kotlin

最早要解决的是按钮样式。后来，卡片和容器也需要圆角、渐变和阴影，于是把这些能力抽出来，让按钮和多种布局容器都能直接配置。在 [SuperFrameLayout 的实现](https://github.com/ansnail/SuperFamily/blob/master/superfamily/src/main/java/top/androidman/SuperFrameLayout.kt)里，可以看到布局如何把圆角和阴影交给绘制组件处理。

### [Loading](https://github.com/ansnail/Loading) · Java

页面和局部视图都可能经历加载、成功、空数据和失败。Loading 用一个适配器集中创建状态视图，页面负责决定何时切换状态，以及点击重试后执行什么操作。[查看状态切换和重试的实现](https://github.com/ansnail/Loading/blob/master/loading/src/main/java/top/androidman/loading/Loading.java)。

### [SmartLayout](https://github.com/ansnail/SmartLayout) · Java

屏幕适配有时以设计稿宽度为基准，有时更关心高度。SmartLayout 支持在应用级配置适配基准，也允许单个 Activity 覆盖配置或跳过适配。[查看接入示例](https://github.com/ansnail/SmartLayout#readme)。
