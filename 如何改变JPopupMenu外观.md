* The following screen capture shows how to change the appearance of JPopupMenu

![](https://raw.githubusercontent.com/freeseawind/littleluck/master/screenshots/14.png)

* The following code shows how to implement:

```Java
//custom PopupMenuBorder
JMenu menuCustom = new JMenu("Custom");

BufferedImage img = LuckRes.getImage("popup_border.9.png");

menuCustom.getPopupMenu().setPopupSize(80, 51);

menuCustom.getPopupMenu().setBorder(
    new LuckNinePatchBorder(new Insets(12, 4, 6, 4), img));

menuCustom.add(new JMenuItem("open file"));

menuCustom.add(new JMenuItem("Edit file"));

```

[view source code](https://github.com/freeseawind/littleluck/blob/master/src_all/src_littleluck/src/test/java/frame/PopupMenuDemo.java)