# ansnail · Academic Profile

I build open-source Android UI components. I’m interested in how views share visual styles, how screens handle failed requests and retries, and how a single design adapts to different screen sizes.

## Selected Projects

### [SuperFamily](https://github.com/ansnail/SuperFamily) · Kotlin

SuperFamily started with button styling. When cards and layout containers needed the same rounded corners, gradients, and shadows, I extracted the drawing logic so different views could share it. [See how SuperFrameLayout delegates drawing](https://github.com/ansnail/SuperFamily/blob/master/superfamily/src/main/java/top/androidman/SuperFrameLayout.kt).

### [Loading](https://github.com/ansnail/Loading) · Java

Loading manages loading, content, empty, and error states for a whole screen or a single view. An adapter creates the view for each state. The screen decides when to switch states and what to do when someone taps Retry. [Explore state changes and retry handling](https://github.com/ansnail/Loading/blob/master/loading/src/main/java/top/androidman/loading/Loading.java).

### [SmartLayout](https://github.com/ansnail/SmartLayout) · Java

Some screens scale to the width of a design mockup, while others use its height. SmartLayout lets an app set a default scaling rule. Individual Android activities can override that rule or opt out of scaling. [See the width and height configuration examples](https://github.com/ansnail/SmartLayout#readme).
