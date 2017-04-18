## `BMTSideTagger` block

This PSet configures the class `ThruMu/BoundaryMuonTaggerAlgo`, which is responsible for finding the muon crossing points for the top, bottom, upstream, and downstream sides of the TPC.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Verbosity | int | 0 | How much junk to spit out. 0 is most quiet |
| Thresholds | vector<float> | [10.0,10.0,10.0] | Pixel Intensity Threshold for each plane |
| Neighborhoods | vector<int> | [10,10,10] | If we are looking for a crossing wire combo, (u,v,y), we will search all wire combinations of (u+/-n,v+/-n,y+/-n) to locate it |
| BoundaryClusterMinPixels | vector<int> | [10,10,10] | When we cluster in the binned (Y,Z) space, the minimum number of points to define a boundary crossing cluster. Parameter that goes into DBSCAN clustering algo. | 
| BoundaryClusterRadius | vector<int> | [10,10,10] | When we cluster in the binned (Y,Z) space, the radius in cm between points. Parameter that goes into DBSCAN clustering algo. | 
| UseBadChannels | bool | true | When looking for (u,v,y) boundary crossing combos, count bad channels as pixels with charge |

