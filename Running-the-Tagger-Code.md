# Running the Tagger Code

The tagger executable is in `app/TaggerCROI/bin`.

Running it is simply:

    cd $LARCV_BASEDIR/app/TaggerCROI/bin
    ./run_tagger tagger.cfg



## Inputs

Before running though, you need to setup the input and output, all within `tagger.cfg`.

Paths to the input larcv files you want to run on should go into a text file, in this note, we'll call it `input_larcv.txt`.

Likewise, the corresponding larlite file paths should go into a text file, here `input_larlite.txt`.

The larlite file needs to contain:

  * Set of opflash products. The code has been tested by flashes made by SimpleFlash and OpFlash algorithsm
  * ChStatus product which provides the list of badchs (note: can use larcv version of product instead)

The LArCV file needs to contain:

  * TPC images
  * ChStatus product which provides the list of badchs (note: can use larlite version of product instead)

## Configuration File

An example configuration file can be found in `tagger.cfg`. We cover the parameters for setting up the input and output here. More details on the configuration file, which also controls the behavior of the algorithms and what is written out, can be found on the [Tagger Configuration File]() page.

### Parameters to setup before running

  * Set `IOManager:ReadOnlyDataName`. This is a list of trees that the LArCV IO manager will read it. If blank, all trees are loaded from disk for each event. But to save time, one can choose which trees should be loaded.  See below on how to pick which trees to load.  You'll want the `Image2D` tree that contains the TPC images. Leave this blank if unsure.
  * Set`IOManager:ReadOnlyDataType`. This pairs with the above variable, tellingn the IO Manager what kind of data is stored in the tree. The data types are:

        0: `Image2D`
        1: `ROI`
        2: `ChStatus`
        3: `Pixel2DCluster`

    The length of this list should match that of `IOmanager:ReadOnlyDataName`.

  * Set `StorageManager:ReadOnlyProducers`. This does the same thing as `IOManager:ReadOnlyDataName` except for larlite data trees.
  * Set `StorageManager:ReadOnlyDataTypes`. This does the same thing as `IOManager:ReadOnlyDataType` except for larlite data trees. One specifies the data type by a string containing the class name. For example to load a `larlite::opflash` data tree, provide "opflash". The length of this list should match that of `StorageManager:ReadOnlyProduers`.
  * Set `InputLArCVImages` to the name of the TPC `Image2D` branch
  * Set the list of opflash tree names in `BMTFlashTagger:OpflashProducers` (e.g. `["simpleFlashBeam","simpleFlashCosmic"]`)
  * The output larcv file name is set in `IOManager:OutFileName`
  * The output larlite file name is set in `StorageManager:OutFileName`
  * The source of the ChStatus data. Set `ChStatusDataType`. Choose either "LARCV" or "LARLITE".