# Overview
Both the COPY and XCOPY commands are used to copy files onto the computer being setup. **Caution: These commands will overwrite any existing file with the same name without prompts or warnings!**

## COPY
The copy command is used for copying files from the directory where Computer Setup is located. Specifically, the "Files" directory that Computer Setup makes during its initial setup. Using the COPY command allows you to copy from the same child directory without having to know the drive that Computer Setup is executing from. This command is especially useful when executing Computer Setup from a USB flash drive or another portable medium as it can mount as any drive letter and the command will stay the same.

## XCOPY
The XCOPY command is similar to the COPY command except that it is used to copy a file from an external location. Note that the external location's drive letter needs to stay the same across different systems. This command would come in handy if copying system files that are always in the same location.

## Usage

