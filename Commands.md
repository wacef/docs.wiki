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

