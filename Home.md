## Introduction
littluck is a cross platform Java Swing LookAndFeel

## Features
* Translucent shadow window border
* LCD font for translucent window
* Flattening interphase support
* Suspension scrollbar for scrollpane
* Android ninepatch draw support
* Simple and easy extension
* Much more...

## Minimum requirements
* JDK 8+ for littleluck

## Quick Start

Download littluck, Add it to you project.

`Startup.java`<br>

```Java

public class Startup
{
    public static void main(String[] args)
    {
        //  annotate next code
        // System.setProperty("awt.useSystemAAFontSettings", "on");

        EventQueue.invokeLater(new Runnable()
        {
            public void run()
            {
                try
                {
                    LittleLuck.getSingleton().luanchLookAndFeel();
                }
                catch (Exception e)
                {
                    e.printStackTrace();
                }
            }
        }
    }
}

```