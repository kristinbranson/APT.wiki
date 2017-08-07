Path Macros address two needs:

1. You move your movies/experiments to different folders or filesystems.
2. You use the Labeler on multiple machines/platforms, or you collaborate with others working on their own machines.

The Labeler identifies your movies and trxfiles using full filesystem paths. If your data is moved to a new location, these paths will no longer be valid. If you work across multiple machines/platforms, each may use different paths to identify the same networked filesystem location. (Janelia users, see "File Share Paths" on the internal wiki.)

# Macros: Simple Example #
To address this, APT supports the use of macros in moviefile and trxfile paths. For example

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

... do stuff, save project ...
```

Suppose that the next time you open this project, you do so on a different platform, or the data has moved in the interim. APT will see that the paths in the project are no longer valid, and will prompt you for help. At this time you can update the 'dataroot' macro accordingly, and your project will be back in business.

## Adding a movie ##
In the example above, suppose that after doing some work we want to add more movies to the project. To keep the project "portable", we would like to continue using the $dataroot macro in any new movies. 

If macros are defined in a project, then when a movie(set) is added, APT will automatically check to see if any existing macros might apply. When a new movie is added, if any existing macros are applicable then APT will prompt you for the option to use the "macroized" or raw/unchanged path.




% Other methods
lObj.projMacroSetUI(); % set any/all macros with dialog box
lObj.projMacroSet('dataroot','W:\'); % set individual macro
lObj.projMacroRm('dataroot'); % remove

```