# GENERAL TAGGER ALGO PARAMETERS

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| LArCVInputFilelist | string | None | path to text file with lists of larcv file paths for input |
| LArLiteInputFilelist | string | None | path to text file with lists of larlite file paths for input |
| LArCVImageProducer | string | "tpc" | name of tree in input larcv files that contain `Image2D` objects with TPC information |
| DeJebWires | bool | false | Low energy wires are scaled by the `JebWireFactor` below |
| JebWiresFactor | float | 5.0 | amount we scale low energy wires |
| EmptyChannelThreshold | vector\<float>\ | [10,10,10] | We supplement the bad channel list with a list of channels that have no signal on them. This helps us jump over gaps missed by the bad channel database. Hopefuly this because irrelevant over time |
| OpflashProducers | vector\<string\> | ["simpleFlashBeam", "simpleFlashCosmics" ] | list of tree names in the larlite input files that contain opflashes. Will be used to look for cathode and anode crossing tracks. |
| ChStatusDataType | string | "LARCV" | Options are "LARCV", "LARLITE" or "NONE".  Determines which set of files we use to get the ChStatus data base information. Or if "NONE" we won't use it. |
| RunThruMu | bool | true | Run the ThruMu algos |
| RunThruMuTracker | bool | true | Run the tracking part of the ThruMu algos |
| RunStopMu | bool | true | Run the StopMu algos |
| RunCROI | bool | true | Run the CROI selection algorithms |
| SaveThruMuSpace | bool | false | After the thrumu algos are finished. We jettison all but the vital information we need to run the next stage. This helps to keep memory usage of the tagger down when running on the grid. |
| SaveStopMuSpace | bool | false | like the above, but for the StopMu algos |
| SaveCROISpace | bool | false | like the above, but for the CROI algos |
| SaveMC | bool | true | copy over the MC information into the output larlite file |
| SkipEmptyEvents | bool | true | if we encounter an event with no images, if true, we throw an error and stop. Otherwise, skip the events, and keep processing |
| ApplyUnipolarHack | bool | true | We hack the waveform artifacts that occur when the unipolar V plane response is used to deconvolve the unipolar pulse that occurs in the shorted-regions of the wire planes |

# Configuring the Output

## `InputWriteConfig` block

This block controls which input trees are copied over into the output files.
 
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| SaveInputTPC | bool | true | Copy TPC image |
| SaveOpflash | bool | true | Copy opflashes |
| SaveBadChImage | bool | false | save badch image made from chstatus data |
| SaveGapChImage | bool | false | GapCh image combines badch information and also marks columns that are completely empty. If this parameter is true, this image is saved. |

## `ThruMuWriteConfig` block

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| WriteRealSpaceHitsImage | bool | false | The image in (Y,Z) position that shows where boundary wire combinations  are found to have charge. Mostly used for diagnostics. |
| WriteBoundaryPixelImage | bool | false | Image shows in (tick,wire) space the pixels that are marked as being a boundary wire combination. Mostly used for diagnostics |
| WriteAllBoundaryPoints | bool | true | Save all the boundary crossing points found (into a Pixel2DArray) |
| WriteUnusedBoundaryPoints | bool | true | Save the boundary crossing points not connected by a through-going muon track. This is an input into the StopMu algorithm |
| WriteThruMuPixels | bool | true | Pixel2DClusters for each through-going muon track found |
| WriteThruMuTracks | bool | true | larlite track objects for each through-going muon track found. Input to later CROI selection stage. |
| WriteThruMuTaggedImage | bool | false | TPC image where through-going muon track pixels are tagged (>0) |

## `StopMuWriteConfig` block

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| WriteStopMuTracks | bool | true | larlite track objects for each stopping-muon track found. Input to later CROI selection stage |
| WriteStopMuTaggedImage | bool | false | TPC image where stopping-going muon track pixels are tagged (>0) |
| WriteStopMuPixels | bool | true | Write Pixel2DClusters for each stopping-going muon track found |

## `CROIWriteConfig` block

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| WriteUntaggedTracks | bool | true | Write larlite track objects for each contained track found. Input to later to CROI selection stage |
| WriteUntaggedPixels | bool | true | Write Pixel2DClusters for each contained track found |
| WriteSelectedTracks | bool | true | Write larlite track objects that have passed the CROI selection |
| WriteSelectedPixels | bool | true | Write Pixel2DClusters for tracks that have passed the CROI selection |
| WriteCombinedTaggedImage | bool | true | Image where the pixels are labeled as either through-going, stopping, contained, and selected |
| WriteTrackOpFlashes | bool | true | Write the opflash hypotheses created for every track object |

## `MCWriteConfig` block

Control which MC-only information gets copied over, only if `SaveMC` above is true.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| WriteSegment | bool | true | Write segmentation image if its there |
| WriteTrackShower | bool | true | Write the `larlite::mctrack` and `larlite::mcshower` trees to the output |
| MCTrackShowerProducer | string | "mcreco" | producer for mctrack and mcshower trees |
| SegmentProducer | string | "segment" | name of producer for segmentation image tree |

# Configuring the Input

The tagger code setups separate `DataCoordinator`s for the input and output.

## `IOManager` block 

Configures the larcv IOManager.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Verbosity | int | 2 | 2=quiet; 1=more info; 0=verbose |
| IOMode | int | 0 | 0=read-only; 1=write-only; 2=read/write |
| InputFiles | vector\<string\> | [] | Empty. We use the filelists |
| InputDirs | vector\<string\> | [] | Empty. We use the filelists |
| ReadOnlyDataTypes | vector\<string\> | ["tpc","tpc"] | producer names for input |
| ReadOnlyDataName | vector\<int\> | [0,3] | data types for above 0=image2d, 3=chstatus |
| StoreOnlyType | vector\<int\> | [] | not used |
| StoreOnlyName | vector\<string\> | [] | not used |

## `StorageManager` block 

Configures the larlite StorageManager.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Verbosity | int | 2 | 2=quiet; 1=more info; 0=verbose |
| IOMode | int | 0 | 0=read-only; 1=write-only; 2=read/write |
| ReadOnlyProducers | vector\<string\> | ["simpleFlashBeam","sampleFlashCosmics"] | producer names for input |
| ReadOnlyDataTypes | vector\<string\> | ["opflash","opflash"] | data types for above |
| WriteOnlyDataTypes | vector\<string\> | [] | not used |
| WriteOnlyProducers | vector\<string\> | [] | not used |

# THRUMU PARAMETERS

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

# STOPMU PARAMETERS

The stop-mu algo is under construction. Skipping these blocks for now.

# UNTAGGED CLUSTER AND CROI SELECTION PARAMETERS

## `ContainedGroupAlgo` block

Configures the `ClusterGroupAlgo` class.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|


## `TaggerFlashMatchAlgo` block

Configures the `TaggerFlashMatchAlgo` class.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
