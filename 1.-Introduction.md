# Introduction

*  ##  Objectif:

This project aims to develop an embedded Linux SDK dedicated to intelligent robotics.

We needed to create a platform that contains:

   *  A graphical user interface to make things easy for developers to go through the process of editing the system and adapting it to their needs.

   *  An extendible commanding method so it can be used and edited easily.

   *  An event planner or trigger to let the system execute certain commands or actions or launch and interact with third party software in a certain date and time.

Of course, the project should be used in different environments and for different purposes such as home automation, domestic robots, and smart vehicles...

![](https://image.ibb.co/eB6rWQ/pjimage.jpg)


Therefore, our system should accessible and commanded with multiple ways such as GUI, Textual (keyboard) or Voice.

Another major section that should be included in this project is the capability of changing settings graphically.

This project as its name indicates is a Software Development Kit, consequently, it can be extended via features and plugins easily which can be integrated directly into the system and in the command list.

To fulfill all theses needs and more we created `SOFIA`.

*  ##  Sofia:   

![](https://image.ibb.co/dOZNka/Screenshot_from_2017_03_30_10_09_47.png)

Sofia is a [Jarvis](https://github.com/alexylem/jarvis/) based artificial intelligence system.

To start with, we have to first give credentials to [Alexander Méley](https://github.com/alexylem/) for creating Jarvis which made it pretty easy to start one's own smart system.

With that being said, we'll show the features and the contents with what we tried to fulfill the needs described in the first section. 

To start with, Sofia is built completely with `Shell` Scripting language so it can be light and fast to execute.

It comports the main menu which is composed of seven main sections: 

   * First one is `Start Sofia`, it contains a method to start normal functions, troubleshooting mode (it starts with verbose to load all the information in case a user want to submit an issue), a keyboard mode and a service mode (start Sofia on background ).

![](https://preview.ibb.co/k0NCMQ/Screenshot_from_2017_04_12_10_08_49.png)

   * Second section is `Settings`. In this tab, we find general configurations which comport the trigger mode (hotword, key push, physical key) and the default primary settings such as username and trigger (magic word) and the language. There is also audio settings in which we configure the hardware used to capture the sound and to play it also the volume and other sounds configurations. The speech recognitions and speech synthesis settings are also included in this section from which the user can choose the engine to use and configure it. 
   
![](https://image.ibb.co/mYmiT5/rsz_1pjimage_2.jpg)

   * Third part is a link to `commands` list file from which the user can change, reconfigure and add functions to Sofia. This section is described in the [third document](https://github.com/wacef/docs/wiki/3.-Commands) of this wiki.

   * The Fourth section is about `Events`, it is the section where we can trigger Sofia to monitor, notify us or execute certain jobs. To learn more about it visit the [fourth document](https://github.com/wacef/docs/wiki/4.-Events) of this wiki.

   * `Plugins` are the way to extend the functionality of the system that is why we can edit, manage and add them from the fifth section.For now, this section is linked to Jarvis's store but in the next version, it will include multiple ways to install them.The [ninth document ](https://github.com/wacef/docs/wiki/9.-Plugins) demonstrates the way to create custom plugins.

![](https://image.ibb.co/jsdBgQ/Screenshot_from_2017_04_12_11_37_13.png)

   * The last two sections are about contacting us :smile: 