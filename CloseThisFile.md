#### Description
Closes the specified file. Most commonly used to close the INSTALL file when it has completed.

#### Usage
```matlab
CloseThisFile(name)
```
This function closes the file ```name``` if it is open in the editor.

#### Additional Comments
You can customize the display message. The default is ```['--- Closing ', name]```

#### Example 1
```matlab
CloseThisFile(mfilename)
```
Close the called file.

#### Example 2
```matlab
CloseThisFile('INSTALL_Submission')
```
Close the file named INSTALL_Submission.