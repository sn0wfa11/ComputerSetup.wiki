# Overview
Both the Basic Setup and Post Setup sections run on the same set of commands but they are stored in different files. The Basic Setup section pulls commands from the basic_setup.txt file. The Post Setup section pulls commands from the post_setup.txt file. Each section will run the commands in the order that they appear in their respective setup files.

Each of the files has an commented section at the top with basic usage descriptions and examples. This page will expand on those examples.

ComputerSetup reads these files line by line and stops at empty space. So, do not use empty lines in these files. You can use # at the beginning of any one that you want ComputerSetup to ignore.

`# This is a comment line in basic_setup.txt or post_setup.txt`

All lines are parsed by semicolons between values.  Example:

`XCOPY;E:\host;C:\Windows\System32\drivers\etc`

# Commands
### CMD command
The CMD command is one of the most powerful commands that can be run by ComputerSetup. I will execute commands through the Windows Command Shell and the output of the command will be displayed in the Output section. The syntax is very simple.

`CMD;'System Command'`

You can do quite a bit with CMD, anything that you can do from a Windows Command Prompt.  Here are a few examples:

**Add a persistent route**

`CMD;route add -p 10.70.0.0 10.10.239.130 mask 255.255.0.0`

****