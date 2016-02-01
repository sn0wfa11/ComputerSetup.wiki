# Overview
Both the Basic Setup and Post Setup sections run on the same set of commands but they are stored in different files. The Basic Setup section pulls commands from the basic_setup.txt file. The Post Setup section pulls commands from the post_setup.txt file. Each section will run the commands in the order that they appear in their respective setup files.

Each of the files has an commented section at the top with basic usage descriptions and examples. This page will expand on those examples.

ComputerSetup reads these files line by line and stops at empty space. So, do not use empty lines in these files. You can use # at the beginning of any one that you want ComputerSetup to ignore.

`# This is a comment line in basic_setup.txt or post_setup.txt`

All lines are parsed by semicolons between values.  Example:

`XCOPY;E:\host;C:\Windows\System32\drivers\etc`

# Commands
### [CMD command](https://github.com/jhale85446/ComputerSetup/wiki/CMD-Command)
