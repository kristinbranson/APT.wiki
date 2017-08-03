Path Macros address two needs:

1. You move your movies/experiments to different folders or filesystems.
2. You use the Labeler on multiple machines/platforms, or you collaborate with others working on their own machines.

The Labeler identifies your movies (and trxfiles) using full paths. If the location of your movies changes, those paths will no longer be valid. If you work across multiple machines/platforms, they may use different paths to identify the same networked filesystem location. (Janelia users, see "File Share Paths" on the internal wiki.)

To address this, you can use macros in your movienames:

```
>> lObj = Labeler;
... open project ...
>> lObj.movieFilesAll
ans = 
    'C:\here\is\a\windows\path\movie1.avi'
    'C:\here\is\a\windows\path\movie2.avi'

>> lObj.movieFilesMacroize('C:\here\is\a\windows\path','dataroot')
>> lObj.movieFilesAll
ans = 
    '$dataroot\movie1.avi'
    '$dataroot\movie2.avi'
>> lObj.movieFilesAllFull % this is the macro-expanded version of .movieFilesAll
ans = 
    'C:\here\is\a\windows\path\movie1.avi'
    'C:\here\is\a\windows\path\movie2.avi'
>> lObj.projMacros
ans = 
    dataroot: 'C:\here\is\a\windows\path'

... now open same project in Linux, and you will be prompted to change your macro as appropriate for Linux ...

% Other methods
lObj.projMacroSetUI(); % set any/all macros with dialog box
lObj.projMacroSet('dataroot','W:\'); % set individual macro
lObj.projMacroRm('dataroot'); % remove

```