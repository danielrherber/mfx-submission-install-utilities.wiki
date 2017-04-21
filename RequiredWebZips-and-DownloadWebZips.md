#### DownloadWebZips
```matlab
DownloadWebZips(zips,outputdir)
```
This function utilizes the structure ```zips``` defined in RequiredWebZips to download and extract each zip file in the folder specified by ```outputdir```. The function temporarily changes the working directory to the location of the calling file so that the zips can be downloaded (this assumes that current file has write permissions). The zip files are deleted after they have been extracted and moved.

#### RequiredWebZips
```matlab
RequiredWebZips
```

This function specifies web zips required for the submission. This includes MFX submissions and GitHub projects as they are typically downloaded as zip archives. The zip files are extracted and placed in a specified directory using DownloadWebZips. Three fields for the structure ```zips``` are required:

- ```zips(ind).url``` : url of the zip file to be downloaded
- ```zips(ind).name``` : name to display on the command window
- ```zips(ind).test``` : function to test to see if the project is already in your path (so it won't be downloaded)

where ```ind``` is the sequential index starting from 1 for each zip file that needs to be downloaded.

You will also need to specify ```outputdir``` so that DownloadWebZips can be called. This is the output directory that the files will be placed in.

##### Example
```matlab
ind = 0; % initialize

ind = ind + 1;
zips(ind).url = 'https://github.com/altmany/export_fig/archive/master.zip';
zips(ind).name = 'MFX 23629';
zips(ind).test = 'export_fig';

ind = ind + 1;
zips(ind).url = 'http://www.mathworks.com/matlabcentral/mlc-downloads/downloads/submissions/40397/versions/7/download/zip/mfoldername_v2.zip';
zips(ind).name = 'MFX 40397';
zips(ind).test = 'mfoldername';

% output directory path
full_fun_path = which(mfilename('fullpath'));
outputdir = fullfile(fileparts(full_fun_path),'include');
```
The ```zips``` structure specified above will download the GitHub project export_fig and the MFX mfoldername. These files will be placed in the folder ```%submissionroot/include```.