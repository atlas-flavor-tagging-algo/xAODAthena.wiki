This is a list of branches we want to dump from the xAOD

High Level Variables
====================

High level variables come from single-b tagging. Single-b tagging relies on having
a track selection within the fat jet. We want to use the following algorithms:

 - [x] ExKt (with two subjets)
 - [ ] VR cone around track jets (need Nikola's Hack™)
 - [ ] Fixed R cone around track jets (probably don't need this at all)
 - [ ] K-means clustering of secondary vertices

Within these algorithms, we want the following discriminants:

Track based
-----------
 - [x] MV2
 - [ ] JetFitter **TODO:** get list of useful [variables from Yonatan Shlomi][ctag]
 - [ ] IP3D (pu, pb, pc)
 - [ ] SV1 **TODO:** add list of variables

Calo based
----------
 - [ ] N-subjettiness
 - [ ] C2, D2
 - [ ] Jet Mass

What kind of trimming should we use?

Low Level Variables
===================

Tracking
--------
 - [x] non-lifetime-signed d0, z0
 - [ ] track parameters
 - [ ] track covariance
 - [ ] track quality

Vertex
------
Note that we always want position and covariance, and associated tracks
 - [ ] jetfitter clustered vertices
 - [ ] jetfitter 2-track vertices
 - [ ] jetfitter 1-track vertices 
 - [ ] SV0/1 clustered vertex
 - [ ] SV0/1 2-track vertices
 - [ ] MSV clustered vertices
 - [ ] MSV 2-track vertices

Calo Clusters
-------------
 - [ ] Cluster **TODO:** figure out the parameterization
 - [ ] Calo cells?

Muon
----
 - [ ] muon fit quality
 - [ ] track association


[ctag]: https://indico.cern.ch/event/476372/contribution/2/attachments/1230759/1806100/c_tag_update_18_2_2016.pdf