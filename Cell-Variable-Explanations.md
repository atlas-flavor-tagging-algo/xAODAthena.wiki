There seems to be a [very nice paper][paper] that explains what all these [calo-cell variables listed on LXR][lxr2] mean. Here's a breakdown:

 - `clusterSize`: No idea, is always 11
 - `ISOLATION`: explained in 4.2.5 of the linked paper
 - `LATERAL`: **Cluster width?**
 - `LONGITUDINAL`: **Cluster Depth?**
 - `SECOND_LAMBDA`: **No idea**
 - `SECOND_R`: **No idea**
 - `CENTER_LAMBDA`: **No idea**
 - `CENTER_MAG`: Distance between cluster center of gravity and the center of ATLAS
 - `ENG_POS`: **No idea**
 - `EM_PROBABILITY`: **No idea**
 - `ENG_FRAC_MAX`: **No idea**
 - `FIRST_ENG_DENS`: **No idea**

[paper]: https://cds.cern.ch/record/1967028
[lxr]: http://acode-browser2.usatlas.bnl.gov/lxr-rel20/source/atlas/Calorimeter/CaloRec/python/CaloClusterTopoGetter.py#0200
[lxr2]: http://atlas-computing.web.cern.ch/atlas-computing/links/nightlyDocDirectory/CaloEvent/html/classCaloClusterMoment.html