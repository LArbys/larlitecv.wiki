## `BMTSideTagger` block

This PSet configures the class `ThruMu/BoundaryMuonTaggerAlgo`, which is responsible for finding the muon crossing points for the top, bottom, upstream, and downstream sides of the TPC.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Verbosity | int | 0 | How much junk to spit out. 0 is most quiet |
| Thresholds | vector\<float\> | [10.0,10.0,10.0] | Pixel Intensity Threshold for each plane |
| Neighborhoods | vector\<int\> | [10,10,10] | If we are looking for a crossing wire combo, (u,v,y), we will search all wire combinations of (u+/-n,v+/-n,y+/-n) to locate it |
| BoundaryClusterMinPixels | vector\<int\> | [10,10,10] | When we cluster in the binned (Y,Z) space, the minimum number of points to define a boundary crossing cluster. Parameter that goes into DBSCAN clustering algo. | 
| BoundaryClusterRadius | vector\<float\> | [10,10,10] | When we cluster in the binned (Y,Z) space, the radius in cm between points. Parameter that goes into DBSCAN clustering algo. | 
| UseBadChannels | bool | true | When looking for (u,v,y) boundary crossing combos, count bad channels as pixels with charge |
| SaveMatchImages | bool | false | Save to an Image2D, (Y,Z) and (tick,wire) images that mark where boundary crossing combinations were found. Used for diagnostics/debugging. |
| TypeModifier | vector\<float\> | [1.0,1.0,0.5,0.5] | Changes the neighborhood size for each of the 4 boundary types: top, bottom, upstream, downstream. Provides more control for boundary search. |

## `BMTFlashTagger` Block

These parameters configuration the `FlashTaggerAlgo` located in `app/ThruMu`.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Verbosity | int | 0 | How much junk to spit out. 0 is most quiet |
| EndPointClusteringAlgo | string | "segment" | Options: "segment" to use method of finding track ends that looks for 3D-consistent line segments in-time with the flashes. "cluster" which finds charge clusters instead. |
| ChargeThreshold | vector\<float\> | [10.0,10.0,10.0] | Pixel intensity thresholds for each plane |
| ClusteringMinPoints | vector\<int\> | [3,3,3] | Minimum number of pixels required to make a charge cluster |
| ClusteringRadius | vector\<float\> | [5,5,5] | Maximum distance between nearest pixels with charge to form a cluster |
|EndpointTimeNeighborhood | vector<\float\> | [10,10,10] | Ticks to search around a charge cluster to determine if it is a track end. |
|TriggerTick | float | 3200.0 | TPC tick where event trigger occurs |
|MicrosecondsPerTick | float | 0.5 microseconds per tick. This is the TPC clock |
|DriftDistance | float | 258.0 | Distance between anode and cathode in cm |
|DriftVelocity | float | 0.111436 | cm per microsecond |
|CathodeDriftTickCorrection | float | -75.0 | tick offset off the full drift time to get a good cathode end match. basically a fudge factor |
|FlashZRangeExtension | float | 0.0 | What fraction of the flash width should be added to the ends in order to help match the flashes. Another fudge factor |
| MaxTriArea | float | 10.0 | when making plane-matching charge clusters, this is the largest intersection triangle allowed to define the 3-plane combinations as 3D consistent |

## `ThruMuTracker` Block

These parameters configure the `ThruMuTrackerAlgo` class in `app/ThruMu`.  This algorithm draws a line between the boundary end points found above in order to locate through-going muons.  The line that can be drawn is done either with `Linear3DChargeTaggerAlgo`, which draws straight lines, or with `AStar3DAlgo`, which finds a path of charge between the end points. This can be done in passes, we attempt to find through-going muons multiple times. The first pass has strict requirements. Later passes can relax those requirements.  Once two end points are connected during a pass, they are no longer evaluated.  We allow this flexibility in order to draw help draw more accurate lines.

As a result, this parameter block will contain sub-blocks that configure the passes above.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Verbosity | int | 0 | How much junk to spit out. 0 is most quiet |
| NumPasses | int | 1 | How many passes do we run |
| TaggingNeighborhood | vector\<int\> | [5,5,5] | After we have found 3D paths through the detector, we go back and project into the image, looking to associate pixels with charge to those tracks.  The neighborhood values for each plane dictate the square-size we look for charge around the projected point in the planes. |
| PixelThresholds | vector\<int\> | [10,10,10] | Pixel intensity value threshold for deciding on what pixels to care about. |

### `ThruMuPassConfig<X>` subblocks
