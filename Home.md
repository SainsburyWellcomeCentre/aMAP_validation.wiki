# Segmentation Validation Pipeline 
This is the documentation of our pipeline to compare the performance of automated segmentation methods to that of human raters, as used in the aMAP publication.

## Overview 
The following brain datasets are used:

### Parameter Search
  * MV_Ntsr1_165_StitchedImagesPaths_Ch02_12.5-ZsmoothedAffRegNoTrans.nii
  * CR_Syt6_cre_rfp_35_StitchedImagesPaths_Ch03_0-2399-noRep-12.5-ZsmoothedAffNoTrans.nii

### Scoring
  * ER_Glt25d2Cre_9_5umstack_Ch01_12.5-zSmoothedAffRegNoTrans.nii
  * GAD67GFP_223_StitchedImagesPaths_Ch02_12.5-ZsmoothedAffRegNoTrans.nii
  * MV_131017_MV_7_StitchedImagesPaths_Ch02_12.5-ZsmoothedAffRegNoTrans.nii
  * Ntsr1_169_StitchedImagesPaths_Ch02_12.5-ZsmoothedAffReg2NoTrans.nii

These files can be found in the "downscaledBrains" folder at [this GIN repository](https://gin.g-node.org/brainglobe/amap_validation). The validation itself consists of the following steps:

  1.  Generation of STAPLE/SBA agreement segmentations
  2.  Dice-Scoring of users
  3. _[optional]_ Automated Registration/Segmentation of "Parameter Search" brains using the required parameter range
  4. _[optional]_ Scoring of all segmentations from [3] to obtain the optimal parameters
  5. Automated Registration/Segmentation of "Scoring" brains
  6. Dice-Scoring of automated Segmentation

Steps [3] and [4] are only necessary if the user wishes to find the optimal parameter for a given segmentation method rather than test it with predefined parameters. Steps [3] and [4] will have to be performed/implemented by the user.

## [1]: Generation of agreement segmentations
Please see **createAgreementSegs.m** for a documented script showing how to create agreement segmentations.

## [2]: Dice-Scoring of users
This step is done with the same module used in step [6] (see below).

## [5]: Automated Registration
Step [5] will need to be performed by the user, either using aMAP (see [documentation](https://github.com/SainsburyWellcomeCentre/aMAP/wiki)) or another image registration/segmentation tool to register the [atlas used in our publication](https://github.com/SainsburyWellcomeCentre/aMAP/wiki#amap-package-download) to the individual datasets. Since this step is dependent on the software used for registration, it will differ for each program. As a general rule, the registration software should ideally either put all segmentation results in a common folder or in different sub-folders of a common folder. Example scripts for performing such segmentations with NiftyReg or Elastix can be found in the "registrationRunners" folder (the paths in the scripts would have to be adapted to suit the machine they run on).

## [2]&[6]: Scoring
This step takes the results from the automated registration and scores them against the segmentations of human raters on the same data. Please see **scoreSegmentations.m** for a documented script showing how to score human and automated segmentations.

### Config Files
The scoring routine depends on three config files in the [YAML](https://en.wikipedia.org/wiki/YAML) format, two of them will have to be edited by the user to suit their system:

#### globalData.yml
This configuration file contains global parameters, such as the paths to the necessary data folders.

* **defaultRegistration:** The ID string of the registration used by the segAnalyser when initialized without specifying a registration ID. Set to '128HistoBins_Ln6Lp4Smo1', which is the ID of the registration used in the publication.
* **trainingBrains:** List of the names of the brains used for finding optimal segmentation parameters. {MV_Ntsr1_165, CR_Syt6CreRfp_35}
* **manSegBaseDirs:** List of the base directories containing the manual segmentations. **This will need to be adjusted by the user!**
* **manSegNiiDirBase:** Base-name of the directory where the userRater module will store the .nii versions of the manual segmentations. The name of the folder will be extended by suffixes to specify the scale and (if relevant) range used to generate them. **This will need to be adjusted by the user!**
* **stapleDirBase:** Base-name of the directory where the userRater module will store the results of the staple analysis. The name of this folder will be extended in the same way as ManSegNiiDirBase. **This will need to be adjusted by the user!**
* **atlasPath:** Path to the atlas segmentation file to be used for the analysis. **This will need to be adjusted by the user!**
* **paramSearchCppDir:** Path to the directory where the parameter search will store the registered atlases. This is only relevant when attempting a parameter search, in which case it needs to be changed to point to an empty directory with sufficient disk space.
* **resampleDir:** Path to the directory where the resampled (registered) atlases will be written. **This will need to be adjusted by the user!**
* **tmpDir:** Path to store intermediate calculation results. **This will need to be adjusted by the user!**
* **stackSize:** Z-size of the stack used by the manual raters.
* **scale: 0.25** Attempting to score the segmentation on the full resolution is currently not possible. Hence, this specifies the x/y downscaling factor applied to the user segmentations (native x/y size is 1µm).

#### registrations.yml
This file describes the registrations performed by the user in step [5]. An aMAP/NiftyReg and an Elastix registration are contained in that file, but they serve merely to demonstrate the syntax. The following parameters have to be set by the user for each registration that should be scored:

  * **atlasDir**: Either the directory containing all the registered atlas (segmentation) files (e.g. when using NiftyReg) or the base directory for the registration (e.g. when using Elastix).
  * **atlasNames**: A list pointing to the individual registered atlas (segmentation) files. Combining atlasDir and each entry of atlasNames (using matlab's fullfile command) must result in the full path to the registered atlas files.
  * **idString**: A unique identifier for the current registration
  * **date:** The date the registration was performed on.