Welcome to the asu_bc wiki!

To create a hard link to a bot in your pycharm project:  
  
1. Open file explorer  
2. Find bots directory.
3. Open PowerShell as admin in that directory (option should be in the dropdown at top-left of the window)
4. Use the command "New-Item -Path C:\LinkDir -ItemType SymbolicLink -Value F:\RealDir" to make a hard link.  