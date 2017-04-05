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

_After the _ `==` we find the `shell` command to be executed, you can use also the following variables and functions:
* `say`: to make Sofia talk
* `$trigger`: the name of `SOFIA` as defined in Settings > General > Magic Word
* `$username`: your name as defined in Settings > General > Username
* `order`: the command that has been recognized