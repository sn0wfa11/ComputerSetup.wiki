The REG command is used to import Window registry entries from a .REG file. When used correctly this command is very powerful and can save an installer quite a bit of time on complex setup procedures. Below is an example of importing ODBC connections so that they do not have to be setup manually.

**Warning: This command will place entries into the Windows registry without warning or prompts!**

Syntax:

`REG:'path and .REG file'`

### Example
This is an example of how to use the REG command to import ODBC connections into a new computer. (This example assumes 64 bit Windows using the 32 bit ODBC Connections.)

Start on a computer that already has the ODBC Connections that you want. (You can write these yourself in a .REG File if you know the formatting.)
* Run 'REGEDIT' as Administrator.
  * Navigate to Key: `HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\ODBC\ODBC.INI`
  * Right click on the above-listed key and select "Export"
  * Save the file to your Computer Setup "Files" directory as ODBC.reg or similar file name.

* In either the Pre or Post Setup files create an entry for the REG command as such:

  `REG;\Files\ODBC.reg`

When this command is run, it will import the registry keys that you saved off and the ODBC connections will be added to the new computer.