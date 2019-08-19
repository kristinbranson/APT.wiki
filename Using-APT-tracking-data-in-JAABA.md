## Overview
[JAABA](http://jaaba.sourceforge.net/) is software developed by the Branson lab for interactive training of behavior classifiers based on trajectory data. We modified JAABA to use part tracking data from APT as tracking input to behavior classification. 

## How to use APT data in JAABA

### Requirements
Recent version of JAABA https://github.com/kristinbranson/JAABA
APT project file (.lbl file)
Movie tracked with APT project (.trk file)

1. StartJAABA, create new project, and chose 'Target type' = Import from APT
2. Select APT project file (.lbl file). JAABA reads landmark information from project file.
Opens APTProject GUI
1. Select whether project has body tracking trx data and JAABA target type
1. List landmark pairs which will be used to calculate features (examples)
1. List landmark triplets which will be used to calculate features (examples)
1. If you have custom landmark features, list feature name(s). 



