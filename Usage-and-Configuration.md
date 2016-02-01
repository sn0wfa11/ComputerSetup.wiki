# Overview
ComputerSetup has five sections to aid you in setting up corporate computers. Each section will be described in more detail below.

### Basic Setup Section
This section uses a form of scripting stored in the basic_setup.txt file. This section is for operations that need to be performed before installing any applications on the computer. These would be things such as setting up persistent routes, copying required files, replacing the host file, etc. The 'Files' directory is there for you to store any files that may need to be copied during this phase.

Each entry into the Basic Setup Section will have a check box next to it. Un-check any items that you do not want to be run on the machine you are working on. When ready click the "Go!" button for this section. The output box will display the status of each command.

See [Configuring setup.txt files in ComputerSetup] for additional information.

### Application Installation Section
This section lists all install executable in the Applications directory.

### Link Copy Section
This section lists all links in the Links directory.

### Post Setup Operations Section
This section uses a form of scripting stored in the post_setup.txt file.

### Output Section
This section displays the output of operations and commands.