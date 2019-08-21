## Overview
[JAABA](http://jaaba.sourceforge.net/) is software developed by the Branson lab for interactive training of behavior classifiers based on trajectory data. We modified JAABA to use part tracking data from APT as tracking input to behavior classification. If you have not used JAABA before, please refer to [JAABA](http://jaaba.sourceforge.net/) for general software use instructions. 

## How to use APT data in JAABA

### Requirements
* Recent version of JAABA https://github.com/kristinbranson/JAABA (post 20190801) 
* APT project file (.lbl file)
* Movie tracked with APT project (.trk file)

## Steps for setting up JAABA project with APT features

StartJAABA, create new project, and chose 'Target type' = Import from APT.

Select APT project file (.lbl file). JAABA reads landmark information from project file. This opens APTProject GUI. 

In APTProject GUI:
* Select whether project has body tracking trx data and if it does JAABA target type
* List landmark pairs which will be used to calculate features ('1 2, 2 3')
* List landmark triplets which will be used to calculate features ('1 2 3, 2 3 4')
* If you have custom landmark features, list feature name(s). 

When finished hit 'Done', and this returns to you JAABA project set up. Proceed as normal for JAABA projects. 

After adding experiment directory to project, GUI will list apt features as missing and ask 'Generate now?' 
Push 'Yes' button if you want to generate APT features. 

This is followed by 'Regenerate existing file?' GUI. You should select 'Leave Alone' if nothing has changed since you generated body tracking based features. 

## Features computed

### Per Landmark
**Global reference frame**
* velmag - velocity magnitude in global reference frame

**Body reference frame**
* velmag - 
* distcenter
* ddistcenter
* x
* y
* dx
* dy
* dtheta
* sin
* cos

### Per Pair
* x
* y
* dx
* dy
* dtheta
* sin
* cos
* areaswept

### Per Triad
* area
* darea
* sin
* cos
* dangle
* dlen


