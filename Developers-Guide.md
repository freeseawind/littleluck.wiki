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

1. How to solve the problem of the white screen by switching the Chinese input method of the translucent window.

   Add the following code：`System.setProperty("sun.java2d.noddraw", "true");`

2. How to solve the use of translucent window after the JRootPane is also translucent.
   
   As long as the JRootPane to add a completely opaque sub components can be solve.

3. How to solve the problem of translucent window font.
   
*    Use Microsoft YaHei font in the Windows platform, dvantages and disadvantages: Showing ineffective on the LCD display,by the more limited font.

*    Use the the following code:`System.setProperty("awt.useSystemAAFontSettings", "on");`,avantages and disadvantages: poor effect on the LCD display, but not the font limit.
*    Use littleluck LookAndFeel,advantages and disadvantages: display and non-transparent forms same, but the need to ensure that sub-assembly is not completely transparent. Such as the need to ensure full and opaque components to render fonts, refer to `freeseawind.swing.LuckPanel` implementation.

next：[Package Structure Description](https://github.com/freeseawind/littleluck/wiki/%E5%8C%85%E7%BB%93%E6%9E%84%E5%92%8C%E7%BC%96%E7%A0%81%E7%BA%A6%E5%AE%9A)