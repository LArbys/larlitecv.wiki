# Running the Tagger Code

The tagger executable is in `app/TaggerCROI/bin`.

Running it is simply:

    cd $LARCV_BASEDIR/app/TaggerCROI/bin
    ./run_tagger tagger.cfg

Before running though, you need to setup the input and output, all within `tagger.cfg`.

Paths to the input larcv files you want to run on should go into a text file, in this note, we'll call it `input_larcv.txt`.

Likewise, the corresponding larlite file paths should go into a text file, here `input_larlite.txt`.

The data products required:

* opflashes [larlite]
* trigger info [larlite]
* Image2D of the TPC [larcv]
* channel status object [either larcv or larlite]