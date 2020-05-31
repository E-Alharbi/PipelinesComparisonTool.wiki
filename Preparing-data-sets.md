1. Download the data sets from here [Data sets](https://webfiles.york.ac.uk/INFODATA/d4cb35df-a42d-4365-b539-9868730d165f/PipeliensComparison/Datasets/) or use your own data sets. 

If you want to use your own data sets, then the data sets folders should contain these files for each data set:
``` 
-mtz file
-fasta file 
-deposited model in PDB format
```
 Each of these should be named in this format PDBID-Resolution-parrot-DM. For example, 
```
-1o6a-1.9-parrot-noncs.mtz
-1o6a-1.9-parrot-noncs.fasta
-1o6a-1.9-parrot-noncs.pdb
```

2. To convert the phases to figure of merit to use in ARP/wARP
```
java -jar RunComparison.jar chltofom data=DatasetsFolder
```
This will create a new folder contains the data sets with figure of merit columns 