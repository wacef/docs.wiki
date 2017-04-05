# Event Trigger

The events option is pretty handy to make Sofia surveil certain actions and lets you know about certain activities and particular events.

You can define your events by selecting `Events` in the main menu.

Sofia is using  `crontab` to plan surveillance and notifications.[Click here](https://doc.ubuntu-fr.org/cron) to know more about CRON.

![](https://image.ibb.co/fy7a5a/Screenshot_from_2017_03_30_10_22_12.png)

You can, of course, write any shell command you like.

However, you can use:

#####  `./sofia.sh -x "Do this"`

This option is quite handy as it allows to trigger actions the same way you speak them.
This makes creation and management of Events easier because your commands/plugins may evolve and you won't have to replicate those updates in the Events.