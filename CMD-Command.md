The CMD command is one of the most powerful commands that can be run by ComputerSetup. It will execute commands through the Windows Command Shell, and the output of the command will be displayed in the Output section. The syntax is very simple.

`CMD;'System Command'`

You can do quite a bit with CMD, anything that you can do from a Windows Command Prompt. For most powerful commands, you want to make sure that you are running ComputerSetup as Administrator.  

Here are a few examples of what you can do:

**Add a persistent route**

`CMD;route add -p 10.70.0.0 10.10.239.130 mask 255.255.0.0`

**Open a port in Windows Advanced Firewall**

`CMD;netsh advfirewall add rule name="Open Port 80" dir=in action=allow protocol=TCP localport=80`

**Reset Winsock**

`CMD;netsh winsock reset`

**Reset the computer's IP assignment**

`CMD;netsh int ip reset`

**Add a new user to the computer**

`CMD;net user John Johns_pw /ADD`