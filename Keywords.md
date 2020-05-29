Tool's keywords:
| keyword | Value type | Default value | Description |Example 
| --- | --- |--- |--- |--- |
DataPath|String |No default|The path for the data sets | DataPath=noncs/
castat2Path| String |No default| The path for castat2 binary file|  castat2Path=./castat2
LogsDirPhenix| String |No default | Logs folder for Phenix| LogsDirPhenix=Logs/
PDBsDirPhenix|String |No default |  PDB folder that built by Phenix| PDBsDirPhenix=PDB/
PhenixAutobuild| String |No default | The path for Phenix.autobuild| PhenixAutobuild=Phenix.autobuild
wArpAutotracing| String|No default | The Path for ARP/wARP auto_tracing.sh | wArpAutotracing=auto_tracing.sh 
LogsDir| String |No default | Logs folder to in the Analyser | LogsDir=Logs/
PDBsDir | String |No default | PDB folder to in the Analyser | PDBsDir=PDB/
ToolName|String |No default | The pipeline name to let the analyser recognize log structure | ToolName= Buccaneer 
NumberofThreads|Number |No default | Number of Threads use in the analyser | NumberofThreads=40
UseInitialModels="F"|F or T| F | Starting from initial model| UseInitialModels=F 
InitialModels| String  | No default | The path for initial model folder|  InitialModels= Buccaneer/PDBs
Buccaneeri2PipeLine| String  |No default |The path for  Buccaneer i2 pipeLine | Buccaneeri2PipeLine=bucrefi2.py
CrankPipeLine| String  | No default | The path for crank pipeline | CrankPipeLine=crank2.py  
PhenixWorkingDirList| String| No default  | The txt file that contains the working dir|  PhenixWorkingDirList=WorkingDir.txt
PhenixMolProbity| String | No default| The path for molprobity| PhenixMolProbity=bin/phenix.molprobity
ExcellPath| String | No default | The Path excel file when you run only molprobity|  ExcellPath=Buccaneer.xlsx 
Pipelines| String| No default | The pipelines that need to be preapred| Pipelines=Phenix,ArpWArp,Buccaneeri1,Buccaneeri2,Buccaneeri2W,Crank,ArpWArpAfterBuccaneeri1 
ChltomDataPath|String | No default |The path for data folder that contians figures of merit| ChltomDataPath=noncsChltofom/  
ccp4i2Core| String| No default |The path for ccp4i2 core folder| ccp4i2Core=trunk #trunk folder contians core folder 
DatafakeAnomalous| String  | No default | the path for the folder that contains the data sets with fake Anomalous | DatafakeAnomalous=noncsFakeWaveFakeWaveFakeAnom/
IntermediatePDBs| String | No default  | The path for intermediate PDB folder to use in the analyser|  IntermediatePDBs=BuccaneerResults/IntermediatePDBs  
IntermediateLogs| String | No default | The path for intermediate Logs folder to use in the analyser|  IntermediateLogs=BuccaneerResults/IntermediateLogs/
UsingMolProbity="T"| F or T| T | Using Mol Probity in the Analyser | UsingMolProbity=T
PhasesUsedCPhasesMatch="HLA,HLB,HLC,HLD"| String  | HLA,HLB,HLC,HLD| Default phases to use in CPhasesMatch| PhasesUsedCPhasesMatch=HLA,HLB,HLC,HLD
UsingRFree="T"| T or F | T | Using R-free in building | UsingRFree=F  
BuccaneerIterations="25"| Number | 25 | number of iterations for Buccaneer |BuccaneerIterations=5
PhenixPhases="hltofom.Phi_fom.phi,hltofom.Phi_fom.fom,parrot.ABCD.A,parrot.ABCD.B,parrot.ABCD.C,parrot.ABCD.D"| String | hltofom.Phi_fom.phi,hltofom.Phi_fom.fom,parrot.ABCD.A,parrot.ABCD.B,parrot.ABCD.C,parrot.ABCD.D | Columns to use for phenix autobuild (using in the Preparer ) |PhenixPhases=hltofom.Phi_fom.phi,hltofom.Phi_fom.fom,parrot.ABCD.A,parrot.ABCD.B,parrot.ABCD.C,parrot.ABCD.D    
DensityModifiedPhenix="F"| T or F | F | To use density modified map in  Phenix AutoBuild|  DensityModifiedPhenix=T 
PhenixRebuild_in_place="False"| False or True |False|  Phenix autobuild keyword to use Rebuild_in_place | PhenixRebuild_in_place=False  
UsingPhenixRebuild_in_place="None"| F or T | None | To make Phenix use Rebuild_in_place | UsingPhenixRebuild_in_place=F
Shelxe|String | No default | Shelxe binary file | Shelxe=/shelxe 
SlurmAccount=""|String |No default  | Workload manager account. This usually given by IT Dept. | SlurmAccount=AAAAA   
SlurmEmail=""|String | No default | Email to use by workload manager to send notification| SlurmEmail=anything@anything.com 
CCP4ModuleLoadingCommand="module load chem/ccp4/7.0.066"|String | No default | Load command and the name of ccp4 module |CCP4ModuleLoadingCommand=module load chem/ccp4/7.0.066  
PhenixLoadingCommand="module load chem/phenix/1.14-3260"|String | No default load command and name of  phenix module| PhenixLoadingCommand=module load chem/phenix/1.14-3260
ShelxeData|String | No default | The path for data folder to use by Shelxe | ShelxeData=ShelxeDatasetsPHIB
MR="F"|T or F | F | if this MR cases | MR=T
FinalPhasesCPhasesMatch="sfcalc.ABCD.A,sfcalc.ABCD.B,sfcalc.ABCD.C,sfcalc.ABCD.D"|String |sfcalc.ABCD.A,sfcalc.ABCD.B,sfcalc.ABCD.C,sfcalc.ABCD.D | Phases obtained from depoisted model| FinalPhasesCPhasesMatch=sfcalc.ABCD.A,sfcalc.ABCD.B,sfcalc.ABCD.C,sfcalc.ABCD.D
PhenixCluster="F"| T or F | F | To use cluster feature in Phenix AutobBuild | PhenixCluster=T 
ReplaceToSingleLetter="F"| T or F | F | Replacing pipelines names by its first letter in comparsion tables 
UpdateResolutionRefmac="F"| | to use resolution that read from Refmac instead of reading it from the file name (help when the file columns has different resolutions ) | ReplaceToSingleLetter=T 
LimitUpdateResolutionFromRefmac="-1"|Number | -1 | limit the resolution that read from Refmac| LimitUpdateResolutionFromRefmac=3.1, meaning the resolutions lower than 3.1 read from Refmac and others take from file name
RemoveDummyAtomsFromInitialModel="F"|F or T | F | Removing ARP/wARP dummy atoms before use as initial model for others pipelines | RemoveDummyAtomsFromInitialModel=F	