Welcome to the ZStruct wiki!

Required input:

* Optimized reactant structures (see “Molecular growing string” > “geometry optimization” tutorial)
* Reactive atoms on each reactant
* Level of theory needed for the calculations
Example input files can be found here:

The files you will find are as follows:

(## in file name refers to a number. e.g, 0001)

| | | 
|:----------:|:-------------|
| frozen##.xyz | Atoms 1-N (N=number of atoms) for reactant ##. Reactive atom numbers are deleted from the file. Atoms listed in file are considered frozen (unreactive) |
| gfstringq.exe | Executable for growing string |
| gscreate | Creates input for growing string |
| inpfileq | Contains constraints and input parameters for growing string |
| LIMITS | Lists elements and the minimum and maximum number of connections that are allowed for each respective element. The final line lists the maximum number of atoms that ZStruct2 will allow to be present in an initial##.xyz file |
| makefrozen | Generates frozen##.xyz – User needs to change the contents of the file to accurately reflect the frozen##.xyz file number (##) value as well as the number of atoms in the respective reactant |
| makeInitialText | executable to print all initial##.xyz files from the scratch directory into a single file |
| makeIsomersText | executable to print all ISOMERS##.xyz files from the scratch directory into a single file |
| qend | Contains the line $end. It gets appended to the end of qchem input files via gscreate |
| qmake_dft | Executable to generate the go_dft.qsh script in the scratch directory. Used to run DFT optimizations on reactants before zstruct2 will run |
| qmake_gsm | Executable to generate the go_gsm_dft.qsh script in the scratch directory. Used to run growing string after ZStruct2 generates the initial##.xyz & ISOMERS## input files |
| qstart | Qchem input for growing string runs |
| react##.xyz | Optimized Cartesian coordinates for a single reactant. Specify new reactants by changing the number. Reactant 1 would be react1.xyz. Reactant 2 would be react2.xyz and so on |
| scratch directory | Directory that contains output from zstruct2 and growing string runs |
| status | Executable that prints out current status of growing string run output, including information about energies, gradients, and success or failure of a TS finding calculation (see “Surface growing string” > “analyzing output” for more details) |
| zstruct.exe | Zstruct2 executable |
| zstruct.qsh | Script to submit ZStruct2 |

An example ZStruct2 calculation can be found “”. The calculations were ran for a reaction between cisplatin, methane, and water.

Steps for running ZStruct2:

**_Step 1: Copy optimized reactant geometries to respective react.xyz files._**

Setup should look as follows:
[reactant1.xyz](https://github.com/ZimmermanGroup/ZStruct/blob/master/react1.xyz)
