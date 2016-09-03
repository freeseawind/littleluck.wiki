## 序言
## 问题
JDK提供了透明窗体API, 可以让窗体完全透明，它能轻松实现一些效果，比如不规则窗体、给窗体添加半透明阴影边框等。
但同时也引起了新的问题:
* 中文输入法切换白屏
* 字体发虚
* 使用透明窗体后JRootPane也透明
* .....

| 观感                 | 字体             | 渲染效果  |
| :--------------------: |:---------------:| :-----:|
| WindowsLookAndFeel   | Microsoft YaHei | ![](https://raw.githubusercontent.com/freeseawind/littleluck/master/screenshots/9.png)|
| MetalLookAndFeel     | Microsoft YaHei | ![](https://raw.githubusercontent.com/freeseawind/littleluck/master/screenshots/10.png) |
| LuckMetalLookAndFeel | Microsoft YaHei | ![](https://raw.githubusercontent.com/freeseawind/littleluck/master/screenshots/11.png) |

## 解决方案

1. 如何解决透明窗体输入法导致白屏问题

   在工程启动前加入如下代码：`System.setProperty("sun.java2d.noddraw", "true");`

2. 如何解决使用透明窗体后JRootPane也透明问题
   
   只要给JRootPane添加一个完全不透明的子组件即可。

3. 如何解决透明窗体字体发虚问题
   
*    在Windows平台下使用微软雅黑字体，优缺点：在LCD显示器上显示效果不佳，受字体限制较多。

*    使用如下代码`System.setProperty("awt.useSystemAAFontSettings", "on");`，优缺点：在LCD显示器上效果不佳，但不受字体限制

*    使用littleluck LookAndFell，优缺点：显示效果和非透明窗体一致,但需要保证子组件是不完全透明。如需要完全不透明的组件且保证字体的渲染，请参照`freeseawind.swing.LuckPanel`的实现方式。

下一篇：[包结构说明](https://github.com/freeseawind/littleluck/wiki/littleluck%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84)