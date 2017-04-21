```matlab
CloseThisFile(name)
```

This function closes the file ```name``` if it is open in the editor. There is a customizable display message and the current message is ```['--- Closing ', name]```. Most commonly used to close the INSTALL file when it has completed.

##### Examples
- ```CloseThisFile(mfilename) % this will close this file```
- ```CloseThisFile('INSTALL_Submission') % this will close the file INSTALL_Submission```