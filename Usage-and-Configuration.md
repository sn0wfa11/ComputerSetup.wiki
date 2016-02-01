# Overview
**Run ComputerSetup as Administrator to ensure that all functionality is available.**

ComputerSetup has five sections to aid you in setting up corporate computers. Each section will be described in more detail below.

### Basic Setup Section
This section uses a form of scripting stored in the basic_setup.txt file. This section is for operations that need to be performed before installing any applications on the computer. These would be things such as setting up persistent routes, copying required files, replacing the host file, etc. The 'Files' directory is there for you to store any files that may need to be copied during this phase, but you can store them anywhere that is accessible to ComputerSetup.

Each entry into the Basic Setup Section will have a check box next to it. Un-check any items that you do not want to be run on the machine you are working on. When ready click the "Go!" button for this section. The output box will display the status of each command.

See [Basic and Post Setup File Configuration](https://github.com/jhale85446/ComputerSetup/wiki/Basic-and-Post-Setup-File-Configuration) for specifics on commands and configuration of the basic_setup.txt file.

### Application Installation Section
This section allows you to stage single file application setup executables for applications that the computer needs. Place single file application setup executables (.exe and .msi) in the 'Applications' directory. ComputerSetup will populate the Applications Installation Section with the files in that directory in the order that the operating system reads them, generally alphabetical. (Use the Basic and/or Post sections if you need applications installed in a specific order.) Each will have a check box next to it. Un-check any that you do not want installed on the computer you are working on. When ready, click the "Go!" button and ComputerSetup will run each of the installers in the order.  ComputerSetup will be minimized during each of the installations and will re-appear when finished.

Note: For installations that are not single file, you will want to use the Basic or Post sections and point the command to the install executable.  See Basic and Post sections for directions.

### Link Copy Section
This section allows you to quickly place links onto the computer's /Users/Public/Desktop so that all users can access the links. Place the links into the 'Links' directory. ComputerSetup will populate this section with the links in that directory and each will have a check box next to it. Un-check any links that you do not want placed on this computer. When ready, click the "Go!" button.  The status will be displayed in the Output section.

### Post Setup Operations Section
This section uses a form of scripting stored in the post_setup.txt file. This section is for operations that need to be performed after installing any applications on the computer. These would be things such as staged installs, odbc connections, etc. The 'Files' directory is there for you to store any files that may need to be copied during this phase, but you can store them anywhere that is accessible to ComputerSetup.

Each entry into the Post Setup Section will have a check box next to it. Un-check any items that you do not want to be run on the machine you are working on. When ready click the "Go!" button for this section. The output box will display the status of each command.

See [Basic and Post Setup File Configuration](https://github.com/jhale85446/ComputerSetup/wiki/Basic-and-Post-Setup-File-Configuration) for specifics on commands and configuration of the post_setup.txt file.

### Output Section
This section displays the output of operations and commands. It times stamps each output so you can keep track of where you are in the setup. It is capable of displaying the output of any command prompt application or command that is run.