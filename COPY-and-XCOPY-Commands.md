Both the COPY and XCOPY commands are used to copy files onto the computer being setup.

**Caution: These commands will overwrite an existing file of the same name in the destination directory without warnings or prompts!**

## COPY
The COPY command is used for copying files from the directory where Computer Setup is located. Specifically, the "Files" directory that Computer Setup makes during its initial setup. Using the COPY command allows you to copy from the same child directory without having to know the drive where Computer Setup is executing. This command is especially useful when running Computer Setup from a USB flash drive, or another portable medium, as it can mount as any drive letter and the command, will stay the same. The usage syntax is below.

`COPY;'path and filename';'destination path'`

## XCOPY
The XCOPY command is similar to the COPY command except that it is used to copy a file from an external location. Note that the external location's drive letter needs to stay the same across different systems. This command would come in handy if copying system files that are always in the same location. The usage syntax is below.

`COPY;'path and filename';'destination path'`

### Examples
Copy a new host file onto the system:

`COPY;\Files\hosts;C:\Windows\System32\drivers\etc`

Copy from a network location:

`XCOPY;\\server\startup.cmd;C:\Windows`
