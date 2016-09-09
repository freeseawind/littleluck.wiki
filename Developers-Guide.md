## The Problem

  JDK provides a translucent api, you can easily create translucent and shaped Windows, etc.. But it also raises new questions:

* Chinese input method switching white screen
* Font virtual
* Translucent window after the use of JRootPane is also Translucent
* .....

| LookAndFeel            | Font            | Effect  |
| :--------------------: |:---------------:| :-----:|
| WindowsLookAndFeel   | Microsoft YaHei | ![](https://raw.githubusercontent.com/freeseawind/littleluck/master/screenshots/9.png)|
| MetalLookAndFeel     | Microsoft YaHei | ![](https://raw.githubusercontent.com/freeseawind/littleluck/master/screenshots/10.png) |
| LuckMetalLookAndFeel | Microsoft YaHei | ![](https://raw.githubusercontent.com/freeseawind/littleluck/master/screenshots/11.png) |

## The Solution

1. How to solve the problem of the white screen by switching the Chinese input method of the translucent window

   在工程启动前加入如下代码：`System.setProperty("sun.java2d.noddraw", "true");`

2. 如何解决使用透明窗体后JRootPane也透明问题
   
   只要给JRootPane添加一个完全不透明的子组件即可。

3. 如何解决透明窗体字体发虚问题
   
*    在Windows平台下使用微软雅黑字体，优缺点：在LCD显示器上显示效果不佳，受字体限制较多。

*    使用如下代码`System.setProperty("awt.useSystemAAFontSettings", "on");`，优缺点：在LCD显示器上效果不佳，但不受字体限制

*    使用littleluck LookAndFell，优缺点：显示效果和非透明窗体一致,但需要保证子组件是不完全透明。如需要完全不透明的组件且保证字体的渲染，请参照`freeseawind.swing.LuckPanel`的实现方式。

下一篇：[包结构说明](https://github.com/freeseawind/littleluck/wiki/%E5%8C%85%E7%BB%93%E6%9E%84%E5%92%8C%E7%BC%96%E7%A0%81%E7%BA%A6%E5%AE%9A)