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

These are sub-blocks configuring each pass. The `<X>` should be replaced by the pass number, which is zero-indexed. For example, the first pass sub-block should be named `ThruMuPassConfig0`.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Verbosity | int | 0 | How much junk to spit out. 0 is most quiet |
| RunLinearTagger | bool | true | Run `Linear3DChargeTagger` first |
| Linear3DMinTrackSize | int | 15 | minimum number of steps (defined later) that the linear track must be to be accepted | 
| Linear3DMinGoodFraction | float | 0.8 | minimum number of good points. |
| Linear3DMinMajorityChargeFraction | float | 0.8 | minimum fraction of steps that, when projected down into the plane, the steps are near charge for 2 out of 3 planes |
| RunAStarTagger | bool | true | Run the `AStar3DAlgo` subject to requirements as specified below |
| AStar3DMinGoodFraction | float | 0.2 | minimum good fraction score from the linear fitter to run the AStar algo | AStar3DMinMajorityChargeFraction | float | 0.2 | minimum Majority Charge Fraction score from the linear fitter in order to run AStar |

### `AStarConfig` sub-sub-block

These parameters are needed inside the pass config block in order to config the `AStar3DAlgo` instance to be run.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Verbosity | int | 0 | How much junk to spit out. 0 is most quiet |
| PixelThresholds | vector\<float\> | [50,50,50] | Threshold for pixels to be considered good. The algorithm will try to follow a path of such pixels from the start to the end point. Note it is higher, because the image is downsampled when AStar is running |
| NeighborhoodSize | vector\<int\> | [5,5,5] | The size of the 3D grid neighborhood around each point that the algorithm inspects in order to decide what its next step should be. Making this larger allows the algorithm to move through the grid faster. The downside is that it can skip to nearby tracks or begin to cut corners |
| StartPadding | int | 3 | Grid points around the start point that are automatically considered valid. Used to help algorithm get going |
| EndPadding | int | 3 | Grid points around the end point that are automatically considered valid. Used to help the algorithm connect to the end |
| LatticePadding | int | 10 | Extra grid points around the 3D lattice defined by making an axis-aligned bounding box around the start and end points. |
| AcceptBadChannelNodes | bool | true | if true, the algorithm is allowed to choose nodes where 1 plane projects into a bad channel region |
| MinNumPlanesWithHitPixel | int | 3 | Number of planes that are required to have a good pixel when a 3D point is projected into them |
| RestrictPath | bool | true | the grid points the algorithm is allowed to choose must be within some radius of the straight line path. Used to limit how much of the 3D grid, the algorithm is allowed to explore.  Helps to speed things up sometimes. |
| PathRestrictionRadius | float | 30.0 | cm. If the above is true, then this is the radius value. |

### `Linear3DConfig` sub-sub-block

These parameters are also included in a `ThruMuPassConfigX` block. It configures the `Linear3DChargeTagger` class.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| PixelThreshold | float | 10.0 | pixel intensity threshold |
| TriggerTPCTick | float | 3200.0 | tpc tick where event trigger occurs |
| StepSize | float | 0.3 | step size in cm when following a 3D path between the start and end points |
| NeighborhoodSquareSize | int | 5 | When we project down into the planes, this is the square size we use to look for nearby pixels with charge |
| NeighborhoodPostTick | int | 5 | We look further in later ticks by this amount for charge. Meant to help with space charge effects, which can make charge look as if it was created closer to the anode |


