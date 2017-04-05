# Commands

Sofia gives you the right to create your own commands.

To do that, you have to select `commands` in the main menu to open the commands file.


![](https://image.ibb.co/dOZNka/Screenshot_from_2017_03_30_10_09_47.png)

This is how it looks

![](https://image.ibb.co/efspYv/Screenshot_from_2017_04_05_12_37_01.png)

_Before the_ `==` we find the expression that will be recognized: 
* Use the `*` to present any word
* Use the `|` to create alternatives
* Use the `(*)` to capture the text and use it with `(1)` in the command section
    * You can capture multiple groups and index it with `(1)`,`(2)`, `(3)` ...
* Use the `>` to create nested commands (listed below)

_After the_ `==` we find the `shell` command to be executed, you can use also the following variables and functions:
* `say`: to make Sofia talk
* `$trigger`: the name of `SOFIA` as defined in Settings > General > Magic Word
* `$username`: your name as defined in Settings > General > Username
* `$order`: the command that has been recognized

## Advice
It is very importing to carefully choose the words and locations of `*` in your order patterns.

Here are a few tips:

* Use discriminated words, avoid words that are too short and too simple
* Use `*` at the end of the words to match their different closings 
    * Ex:` OPEN * DOOR * `will match "Open the door" and "Please open the door"
* The commands defined in the command file are evaluated from top to bottom, put the least discriminating patterns below
    Ex: `OPEN * DOOR * GARAGE` must be placed before `OPEN * DOOR *` in the command file, otherwise it will be `"hidden"` by the last one.
* Finally, if you use a "forward all" command (ex: `* == ...`), it should be placed at the bottom of the file, otherwise the other commands will be `"hidden"`

## Send HTTP requests
```diff
 *TURN*ON*LIGHT*==say "Ok" && jv_curl "http://10.0.0.117/home.php?action=turnon&device=light"
```
You can also make Sofia respond with an HTTP request:
```diff
*WHAT*TEMPERATURE*==say "The temperature is $(curl -s "http://10.0.0.117/home.php?action=info&device=room" | jq -r '.result.temp') degree"
```
## Give multiple orders at once

You can also give several orders at once, such as asking for the time and the weather condition.
Simply configure your command separator in:

Settings > General > Multi-command separator

Initially, it is empty (deactivated), fill it in for example with `then` or `and`.
You will then be able to:

![](https://image.ibb.co/cNicmF/Screenshot_from_2017_04_05_15_22_17.png)


## Nested Commands

Sofia can respond to an order by a succession of questions, in order to build and execute complex commands.
To do this, you must indent the commands with the> character as if it were an email discussion, for example:

![](https://image.ibb.co/iJCytv/Screenshot_from_2017_04_05_15_26_06.png)

Gives you the following discussion:

![](https://image.ibb.co/hUD4Yv/Screenshot_from_2017_04_05_15_39_29.png)

## Comments

You can also deactivate temporarily a command by adding in the start the character `#`: 

 ![](https://image.ibb.co/jhbf6F/Screenshot_from_2017_04_05_15_45_40.png)