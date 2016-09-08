\<APT\>/APTCluster.m is a MATLAB function that has been compiled into binaries located at ~leea30/aptbuild. This function performs training/tracking operations on/with an existing Labeler project, depending on the input arguments. The python script \<APT\>/APTCluster_qsub.py starts qsub jobs that use APTCluster.

APTCluster_qsub.py must be run from the Linux servers and your project, as well as any movies to be tracked, must be accessible over the network filesystem.

**IMPORTANT:** If you have never opened/used your project using the Labeler on Linux, your movie paths may not work. To resolve this, first make sure you can open/train/track with your project on Linux. If you have been using a non-Unix platform, you will probably need to add macros to your moviepaths; see [Path Macros](https://github.com/kristinbranson/APT/wiki/Path-Macros). See also [#8](https://github.com/kristinbranson/APT/issues/8).

Some usage examples:
```
./APTCluster_qsub.py --help
./APTCluster_qsub.py /path/to/proj.lbl retrain --pebatch 10 --multithreaded # performs full retraining of project, saves alongside original project with new name
./APTCluster_qsub.py /path/to/proj.lbl track --pebatch 8 --mov /path/to/movie.avi # tracks one movie
./APTCluster_qsub.py /path/to/proj.lbl trackbatch --pebatch 10 --multithreaded --movbatchfile /path/to/movielist.txt # tracks a list of movies in parallel (one qsub job per movie)
```

The --pebatch specification must always be used; it should be selected empirically based on your project. Use --multithreaded to select a multithreaded build.

**IMPORTANT:** The CPR algorithm is currently quite a memory hog, especially for full retrains, or tracking every frame of a movie, etc. When running multithreaded, it can also multithread quite significantly. At the moment I am usually hitting 60GB vmem usage and multithreading up to 10 cores if I track every frame of a ~5K frame movie. You must investigate and set your -pebatch specification on a case-by-case basis.