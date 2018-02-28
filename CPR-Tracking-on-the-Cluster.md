\<APT\>/APTCluster.m is a MATLAB function that has been compiled into binaries located at ~leea30/aptbuild. This function performs training/tracking operations on/with an existing Labeler project, depending on the input arguments. The python script \<APT\>/APTCluster.py starts cluster jobs that call the compiled APTCluster binaries.

APTCluster.py must be run from the Linux servers and your project, as well as any movies to be tracked, must be accessible over the network filesystem.

**IMPORTANT:** If you have never opened/used your project using the Labeler on Linux, your movie paths may not work. To resolve this, first make sure you can open/train/track with your project on Linux. If you have been using a non-Unix platform, you will probably need to add macros to your moviepaths; see [Path Macros](https://github.com/kristinbranson/APT/wiki/Path-Macros). See also [#8](https://github.com/kristinbranson/APT/issues/8).

For help and usage examples, see
```
./APTCluster.py --help
```

* The --nslots specification should be selected empirically based on your project. Use --multithreaded to select a multithreaded build. The CPR algorithm can be a memory hog, especially for full retrains; it can also multithread significantly when running in multithreaded mode, eg using up to 10 cores while tracking one dataset. You must investigate and set your --nslots specification on a case-by-case basis.
* The --movbatchfile specification expects a textfile with the following format. Linux line-endings are expected.
  * For projects without trx, one full movie path per line.
  * For projects with trx, a two column csv (comma delimited) with one (moviefile,trxfile) pair on each line. The movie comes first.