1. Initial Setup
    + [Step 1: Copy optimized reactant geometries to respective react.xyz files](#step-1-copy-optimized-reactant-geometries-to-respective-reactxyz-files)
    + [Step 2: Generate frozen.xyz files for each reactant using the makefrozen executable](#step-2-generate-frozenxyz-files-for-each-reactant-using-the-makefrozen-executable)
    + [Step 3: Edit the frozen.xyz files so that they only contain the frozen atoms for each respective reactant](#step-3-edit-the-frozenxyz-files-so-that-they-only-contain-the-frozen-atoms-for-each-respective-reactant)
    + [Step 4: Check the inpfileq file](#step-4-check-the-inpfileq-file)
    + [Step 5: Check the LIMITS file](#step-5-check-the-LIMITS-file)
    + [Step 6: Check the qstart file](#step-6-Check-the-qstart-file)
    + [Step 7: Submit zstruct.qsh](#step-7-Submit-zstructqsh)
    + [Step 8: Edit the reactdftX files in the scratch directory](#step-8-edit-the-reactdftx-files-in-the-scratch-directory)
    + [Step 9: Run the qmake_dft executable and run the DFT optimizations](#step-9-run-the-qmake_dft-executable-and-run-the-dft-optimizations)
1. [Step 10: Check ZStruct2 output files.
1. [Step 11: Run the qmake_gsm executable and run the growing string.
1. [Step 12: Check the stringfiles and corresponding output files.