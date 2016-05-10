RUN and XRUN are commands used to execute programs. These operate similarly to COPY and XCOPY.

## RUN
The RUN command is used to execute a program from Computer Setup's directory. This allows you to run the applications from a consistent source directory. The programs placed into the "Application Installation" directory are executed in alphabetical order. This may not always be the best choice for complex setups. The RUN command will allow you to choose when and in which order programs are executed. Below is the usage syntax:

`RUN;'executable to run'`

## XRUN
The XRUN command is similar to RUN except that it executes a program from a directory outside of Computer Setup's directories. This is a good way to run a CMD or BAT file that you just copied over. You can also execute programs from network locations using this command. Below is the usage syntax:

`XRUN;'external executable to run'`

### Examples
Run a CMD file in Computer Setup's Files directory

`RUN;\Files\Command.CMD`

Run an installer from a network location

`XRUN;\\server\install.exe`