# Running the Tagger Code

The tagger executable is in `app/TaggerCROI/bin`.

Running it is simply:

    cd $LARCV_BASEDIR/app/TaggerCROI/bin
    ./run_tagger tagger.cfg


## Example Configuration Files

You can try the following

* tagger_foranalyzer.cfg: saves the most data. Can rerun from the output of this configuration and retry CROI selection
* tagger_forgrid.cfg: saves minimal amount for grid running (not addded yet)

## Sample Input

You can find a sample file to try running on here:

     /uboone/data/users/tmw/dl/mcc8/nue_signal/larcv_0000_0099.root
     /uboone/data/users/tmw/dl/mcc8/nue_signal/larlite_0000_0099.root

This is a sample of 77 intrinsic CCQE nue with a 10 cm fiducial volume cut and a [100,700] MeV cut. The files were produced using MCC8 tools.

## Configuring Inputs

Before running though, you need to setup the input and output, all within `tagger.cfg`.

Paths to the input larcv files you want to run on should go into a text file, in this note, we'll call it `input_larcv.txt`.

Likewise, the corresponding larlite file paths should go into a text file, here `input_larlite.txt`.

The larlite file needs to contain:

  * Set of opflash products. The code has been tested by flashes made by SimpleFlash and OpFlash algorithsm
  * ChStatus product which provides the list of badchs (note: can use larcv version of product instead)

The LArCV file needs to contain:

  * TPC images
  * ChStatus product which provides the list of badchs (note: can use larlite version of product instead)

An example configuration file can be found in `tagger.cfg`. We cover the parameters for setting up the input and output here. More details on the configuration file, which also controls the behavior of the algorithms and what is written out, can be found on the [Tagger Configuration File](https://github.com/LArbys/larlitecv/wiki/Configuring-the-Tagger) page.

### Parameters to setup before running

  * Set `LArCVInputFilelist` and `LArLiteInputFilelist`. These are paths to the text files which contain paths to the LArCV and LArLite files, respectively, you wish to process
  * Set`LArCVImageProducer`. This is the name of the tree that is holding the Image2D objects for the TPC data. (typically "tpc".)
  * Set `OpflashProducers`, which is a list of the opflashes the tagger will use to look for anode/cathode crossing boundaries. (Typical example is `["simpleFlashBeam","simpleFlashCosmic"]`.)
  * Set `ChStatusDataType` to either "LARCV", "LARLITE", or "NONE".  This determines if the larlite or larcv files are used to get the channel status data product and produce a bad channel image. If none is set, all channels are assumed as good. ("NONE" is not recommended.)
  * The output larcv file name is set in `IOManagerOut:OutFileName`
  * The output larlite file name is set in `StorageManagerOut:OutFileName`
  * [Optional] One can choose to configure the LArCV and LArLite IO managers to only specific data from the files. This can help save time and memory. One lists the input trees for the LArCV IO manager using `IOManager:ReadOnlyDataName`.  One lists the input trees for LArLite using `StorageManager:ReadOnlyProducers`.  
  * [Optional] If one sets the above, you also have to tell the IO managers what kind of data each of the trees hold. Set `IOManager:ReadOnlyDataType` for LArCV data; `StorageManager:ReadOnlyDataTypes`for LArLite data.  For LArCV, the IO Manager one specifies the types by through code numbers:

        0: `Image2D`
        1: `ROI`
        2: `ChStatus`
        3: `Pixel2DCluster`

    For LArLite these are specified by names:

        "opflash": for opflashes
        "trigger": for trigger 
        "chstatus": for channel status

    The lengths of these lists should match that of `IOmanager:ReadOnlyDataName` and `StorageManager:ReadOnlyProducers`.

## Configuring Outputs

One has flags for controlling the output of the Tagger. This control is provided in order to trim the output to only those necessary in order to limit memory usage when running on the various clusters. For a description of these flags see the [configuration file wiki page](https://github.com/LArbys/larlitecv/wiki/Configuring-the-Tagger).

    # Write Settings                                                                                                                                                                                          
    InputWriteConfig: {
      SaveInputTPC: false
      SaveOpflash: false
      SaveBadChImage: false
      SaveGapChImage: false
    }
    ThruMuWriteConfig: {
      WriteRealSpaceHitsImage: false
      WriteBoundaryPixelsImage: false
      WriteAllBoundaryPoints: false
      WriteUnusedBoundaryPoints: false
      WriteThruMuPixels: true
      WriteThruMuTracks: false
      WriteThruMuTaggedImage: false
    }
    StopMuWriteConfig: {
      WriteStopMuTracks: false
      WriteStopMuTaggedImage: false
      WriteStopMuPixels: true
    }
    CROIWriteConfig: {
      WriteUntaggedTracks: false
      WriteUntaggedPixels: true
      WriteSelectedTracks: false
      WriteSelectedPixels: true
      WriteCombinedTaggedImage: false
      WriteTrackOpFlashes: false
    }



