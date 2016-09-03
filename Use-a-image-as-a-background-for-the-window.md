* The following screen capture shows a window Use a picture as a background

![](https://raw.githubusercontent.com/freeseawind/littleluck/master/screenshots/12.png)

* The following code shows how to implement:

```Java

// (1)
public class DemoRootPaneUI extends LuckRootPaneUI
{
    //(2)
    public static ComponentUI createUI(JComponent c)
    {
        return new DemoRootPaneUI();
    }
    
    //(3)
    protected MouseInputListener installWindowListeners(JRootPane root)
    {
        MouseInputListener listener = super.installWindowListeners(root);

        if(listener instanceof WindowMouseHandler)
        {
            ((WindowMouseHandler) listener).setDragArea(new LuckRectangle(root));
        }

        return listener;
    }

    // (4)
    public LuckBackgroundPanel createContentPane(LuckTitlePanel titlePanel,
                                                 Container oldContent)
    {
        LuckBackgroundPanel bg = super.createContentPane(titlePanel, oldContent);

        // 设置标题栏背景为空
        titlePanel.setBackgroundNP(null);

        // 设置标题栏字体颜色为白色
        titlePanel.setTitleForeground(Color.WHITE);

        // 设置背景
        bg.setPainter(new LuckCanvas()
        {
            BufferedImage bgImg = LuckRes.getImage("bg.png");

            public void drawComponent(Graphics g, JComponent c)
            {
                Graphics2D g2d = (Graphics2D) g;

                AlphaComposite composite = (AlphaComposite) g2d.getComposite();

                AlphaComposite transulent = AlphaComposite.getInstance(AlphaComposite.SRC_ATOP, 0.8f);

                g2d.setComposite(transulent);

                g2d.drawImage(bgImg, 0, 0, c.getWidth(), c.getHeight(), null);

                g2d.setComposite(composite);
            }
        });

        return bg;
    }
}
```

1. you must extends [LuckRootPaneUI](#).
2. you must overried createUI() method and return which your defined.
3. if you need to custom drag area not only titlepane overried it.
4. you must set draw callback like fllowing:

```Java
bg.setPainter(new LuckCanvas()
{
    BufferedImage bgImg = LuckRes.getImage("bg.png");

    public void drawComponent(Graphics g, JComponent c)
    {
        Graphics2D g2d = (Graphics2D) g;

        AlphaComposite composite = (AlphaComposite) g2d.getComposite();

        AlphaComposite transulent = AlphaComposite.getInstance(AlphaComposite.SRC_ATOP, 0.8f);

        g2d.setComposite(transulent);

        g2d.drawImage(bgImg, 0, 0, c.getWidth(), c.getHeight(), null);

        g2d.setComposite(composite);
    }     
});
```
if you use a dark color image, you may change the title forground color like this:

```Java
// 设置标题栏背景为空
titlePanel.setBackgroundNP(null);

// 设置标题栏字体颜色为白色
titlePanel.setTitleForeground(Color.WHITE);
```

last replace RootPaneUI:

```Java
frame.getRootPane().setUI(new DemoRootPaneUI());
```

[view source code](#)