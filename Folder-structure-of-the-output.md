Depending on the task performed by Oktoberfest, a number of different output folders are generated, containing intermediate processing results. The following heading describe the content and structure of each folder generated.

# Rescoring

## percolator or mokapot
* **rescore.tab**: a tab-separated file containing all matches for Prosit
* **rescore.target.peptides**: a tab-separated file with percolator result containing the target peptide matches for Prosit
* **rescore.target.psms**:  a tab-separated file with percolator result containing the target PSMs matches for Prosit
* **rescore.decoy.peptides**:  a tab-separated file with percolator result containing the decoy peptide matches for Prosit
* **rescore.decoy.psms**:  a tab-separated file with percolator result containing the decoy PSMs matches for Prosit
* **rescore.weights.csv**: a tab-separated file containing the feature weights (Prosit)
* **rescore.log**: a log file containing a copy of all messages that were printed to standard error for Prosit
* **original.tab**: a tab-separated file containing all matches for Andromeda
* **original.target.peptides**:  a tab-separated file with percolator result containing the target peptide matches for Andromeda
* **original.target.psms**:  a tab-separated file with percolator result containing the target PSMs matches for Andromeda
* **original.decoy.peptides**:  a tab-separated file with percolator result containing the decoy peptide matches for Andromeda
* **original.decoy.psms**:  a tab-separated file with percolator result containing the decoy PSMs matches for Andromeda
* **original.weights.csv**: a tab-separated file containing the feature weights (Andromeda)
* **original.log**: a log file containing a copy of all messages that were printed to standard error for Andromeda

## msms
* **<raw_file>.prosit**:  a tab-separated file created after splitting msms.txt file (for each raw file)

## mzML
* **<raw_file>.mzML**: a mzML file generated from the raw file

## data
* **<raw_file>.mzML.hdf5**: a hdf5 file with meta data, raw intensities and mz values (for each raw file)
* **<raw_file>.mzML.pred.hdf5**: a hdf5 file with meta data, raw intensities and mz values, and predicted intensities (for each raw file)

# CollisionEnergyAlignment

* **ce.txt**: one line with the best collision energy
* **<raw_file>.prosit**:  a tab-separated file created after splitting msms.txt file (for each raw file)
* **<raw_file>.mzML**: a mzML file generated from the raw file
* **<raw_file.mzML>.hdf5**: a hdf5 file with meta data, raw intensities and mz values (for each raw file)

# SpectralLibraryGeneration

* **prosit_input.csv**: a tab-separated file with the information necessary for Prositd
* **prosit_input_with_proteins.csv**: a tab-separated file with the information necessary for Prosit including the protein names
* **peptides_spectral_library.csv|msp**: a comma-separated file or msp file containing the spectral library
