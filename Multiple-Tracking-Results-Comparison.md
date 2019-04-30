## Overview

Tracking Results Comparison is intended to facilitate these use cases:
* You track some movies with two or more trackers, say {MDN, DeepLabCut, and Unet}. You export the results to .trk files. This may occur over some period of time. How do the tracking results compare?
* You track some movies with a single tracker, but with varying parameters or pre/postprocessing. For instance, you might titrate the number of training iterations or similar. Again, you would like to visually browse the effects of the titration.

APT currently supports these workflows to some extent using Imported Tracking. However, currently there is at most one set of Imported Tracking results; meanwhile simultaneously visualizing "live" tracking results for multiple trackers is not supported. (Even if this were supported, it is not clear how parameter titration would be handled.)

This functionality can be thought of as enabling an arbitrary number of imported tracking results.

## Usage

It is assumed that you have trained a tracker(s) and tracked movies, generating/exporting a set of .trk files containing tracking results.

