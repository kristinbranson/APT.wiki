\<APT\>/APTCluster.m is a MATLAB function that has been compiled into binaries located at ~leea30/aptbuild. This function performs training/tracking operations on/with an existing Labeler project, depending on the input arguments. The python script \<APT\>/APTCluster_qsub.py starts qsub jobs that use APTCluster.

APTCluster_qsub.py must be run from the Linux servers and your project, as well as any movies to be tracked, must be accessible over the network filesystem.

**IMPORTANT:** If you have never opened/used your project using the Labeler on Linux, your movie paths may not work. To resolve this, first make sure you can open/train/track with your project on Linux. If you have been using a non-Unix platform, you will probably need to add macros to your moviepaths; see [Path Macros](https://github.com/kristinbranson/APT/wiki/Path-Macros). See also [#8](https://github.com/kristinbranson/APT/issues/8).

Some usage examples:
```
./APTCluster_qsub.py --help
./APTCluster_qsub.py --multithreaded -pebatch 16 outdir /path/to/log/dir --cmd "<projfile> retrain" # performs full retraining of project, saves alongside original project with new name
./APTCluster_qsub.py --multithreaded -pebatch 16 outdir /path/to/log/dir --cmd "<projfile> track <moviefile>" # tracks one movie
./APTCluster_qsub.py --singlethreaded -pebatch 3 outdir /path/to/log/dir --cmd "<projfile> track <moviefile>" # tracks one movie
./APTCluster_qsub.py --multithreaded -pebatch 16 outdir /path/to/log/dir --cmd "<projfile> trackbatch <movielistfile>" # tracks a list of movies (in series)
```

The 'singlethreaded'/'multithreaded' options select different builds as appropriate. The -pebatch specification should probably always be used and should be selected/customized for your project. 

**IMPORTANT:** The CPR algorithm is currently quite a memory hog, especially for full retrains, or tracking every frame of a movie, etc. When running multithreaded, it can also multithread quite significantly. At the moment I am usually hitting 60GB vmem usage and multithreading up to 10 cores if I track every frame of a ~5K frame movie. You must investigate and set your -pebatch specification on a case-by-case basis.