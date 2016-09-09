本篇主要介绍littleluck源码包目录结构和编码约定。

## 目录说明
| 包名                 | 描述 |
| :------------------- |:--------------- |
|freeseawind.lf.basic|UI外观委托实现类目录|
|freeseawind.lf.border|提供用于边框实现的类和接口|
|freeseawind.lf.canvas|提供用于图形绘制的类和接口|
|freeseawind.lf.cfg|提供用于加载外观委托和UI资源绑定的接口和类|
|freeseawind.lf.constant|常量类目录|
|freeseawind.lf.controller|提供如JButton这样的组件类|
|freeseawind.lf.event|提供处理由littleluck UI组件所激发的各类事件的接口和类。|
|freeseawind.lf.geom|提供用于二维几何形状相关的类。 |
|freeseawind.lf.img|提供用于创建和修改图像的各种类|
|freeseawind.lf.layout|提供用于布局实现的类|
|freeseawind.lf.utils|工具类目录|
|freeseawind.lf.swing|提供和观感无关的Swing扩展实现类|
|resources/images|图片资源目录|
|resources/i18n|国际化资源配置目录|

## 编码约定
* 以UI结尾的类作为外观委托类的实现，如`LuckToolTipUI.java`。
* 以UIBundle结尾的类作为外观委托类所依赖的资源配置，如`LuckToolTipUIBundle.java`。

[Next:Developers Guide](https://github.com/freeseawind/littleluck/wiki/%E5%BC%80%E5%8F%91%E8%80%85%E6%95%99%E7%A8%8B)