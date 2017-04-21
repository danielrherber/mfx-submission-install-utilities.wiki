#### Description
Adds all the contents of a folder and subfolders to your path. Useful if you want all the project contents to be in the user's path.

#### Usage
```matlab
AddSubmissionContents(name)
```
where ```name``` specifies a file whose current folder will be defined as the root folder when adding the contents to your path.

#### Additional Comments
 You can customize the display message. The default is ```'--- Adding submission contents to path'```

#### Example 1
```matlab
AddSubmissionContents(mfilename)
```
Adds contents using the called function.

#### Example 2
```matlab
AddSubmissionContents('INSTALL_Submission')
```
Adds contents using the location of 'INSTALL_Submission'.
