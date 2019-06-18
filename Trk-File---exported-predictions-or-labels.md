MATLAB .mat file with .trk extension containing variables: 

**pTrk** (numlandmarks x numdimensions x numframes x numtargets) - Contains the position information for tracked points (or labels), unlabeled frames have NaN values. For example: if there are two labeled body points for a single target from a single viewpoint video with 10800 frames, then pTrk is 2x2x10800, where pTrk(1,1,15) is the x coordinate of the first point for frame 15, pTrk(1,2,10400) is the y coordinate of the first point for frame 10400.
 
**pTrkTS**  TimeStamp at which the frames were labelled (or tracked) (-Inf for unlabeled/untracked frames)
 
**pTrkTag**  Occlusion data (numpoints x numframes x numtrx), 0=unoccluded and is the default, 1==occluded and is what you get using shift-click in Sequential labeling mode or the letter o when a point is selected in Template mode.
 
**pTrkFrm** (1 x 1-numframes) These are the frames labeling the 3rd dimension of pTrk (and 4th dimension of pTrkFull). In some cases a TrkFile can be generated where pTrk doesn't cover the whole movie, only a subset, in which case pTrkFrm tells you which frames are covered. The usual case though is that .pTrk covers the entire movie and then .pTrkFrm will be 1:totalNumFrames. Lists all frames in pTrk file including those without tracking data. 
 
**pTrkFull** (numpoints x numdimensions x numreps x numframes)
numreps: the number of CPR 'replicates' or number of 'test shapes' that are propagated using the trained regressor cascade. Some central measure of this cloud of shapes is taken to be the single tracking result. In the param.yaml, this is TestInig:Nrep.
 
**pTrkFullFT** (size of 4thDimpTrkFull x 2) Frame-Target table labeling 4th dim of pTrkFull. 

**pTrkiPt** (size between 1 and numpoints), e.g. [1  2]. These are which points to use (i.e. will label the first dimension of pTrk).  This allows one to, for example, train/track using points {1, 3, 7}, even though there are 8 labeled points. In that case pTrkiPt will equal [1 3 7]. So if pTrkiPt is not [], then numel(pTrkiPt) should always equal size(pTrk,1).

**pTrkInfo**
Information about the tracker used, if applicable.  Empty in the case of manual labels.  
fields: paramFile, param

Exported labels have _labels at the end of automatically generated file name. 