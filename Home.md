# Welcome to the WATex-AI wiki!

## Mission

 **WATex** has three main objectives. Firstly, it's an exploration open-source software using AI learning methods like for water exploration like underground water research, and secondly intend to supply drinking water for regions faced with water scarcity by predicting flow rate (FR) before drilling to limit the failures drillings and dry boreholes. The third objective involves water sanitation for population welfare by bringing a piece of the solution to their daily problems. The latter goal should not be developed for the first release. 
 
## Development progress

Actually, **WATex** works with  Support Vector Machines([SVMs](https://www.csie.ntu.edu.tw/~cjlin/libsvm/)) and the development with pure Python is still ongoing. Other AI algorithms implemented will be added as things progress. To handle some functionalities before the full development, please refer to the `.checkpoints ` folder.

## WATex packages organization 

WATex’s toolbox is structured into **six (06)** packages with different roles: core, analysis, utils, processing, modeling, and viewer packages.
* The _**viewer**_ package only deals with visualization (1D and 2D) while the  _**core **_ is mainly focused on ERP and VES data. It detects from each ERP  the presuming anomaly and computes its geoelectrical features.  
* The _**analysis **_ package deals mainly with ERP and VES data analysis using crossed-table, and principal component analysis(PCA). Its also used for cross-validation tests.  
* The _**processing**_ package is much useful for data sanitization. It is used for features engineering (remove unuseful features or to get new features with new pieces of information) to compute the importance of each geoelectrical feature. The processing package is also used for metrics computation and pipeline building by linking transformers and estimators. 
* The _**utils**_ package is composed of computation and modeling tricks, processing tips, and also provides general tips and specific functionalities. It is used everywhere in all modules. 
* The _**modeling**_ package is a set of supervised learning methods (SL) and unsupervised learning methods (USL). At the time this thesis is written, only the **_sl_** sub-package using SVM  works properly. The other ML methods will be added gradually to achieve the main original goal of WATex’s toolbox.  The Figure below shows the architecture of WATex's toolbox and its future development with each package's role and contents. 


![](https://github.com/WEgeophysics/watex/blob/master/examples/codes/watex_packOrganisations.PNG)



* **Note:** refer to [WATex Objectives](https://github.com/WEgeophysics/watex/wiki/WATex-Objectives) for additionals details. 