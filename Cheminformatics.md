# 1. SMILES code 

SMILES (Simplified Molecular Input Line Entry System) code is a chemical notation which can be used to represent the chemical structure of a variety of molecules and complexes in a format which is readable in a large amount of computer software. Generic SMILES are simple representations and contain information on both atoms and bonds, isomeric SMILES also contain information on isotopic and chiral specifications.  

Any non-hydrogen atoms is specified in the code with single, double, triple, and aromatic bonds are represented by the symbols -, =, #, and :, respectively. For more information on understanding he structure of SMILES code see: 

https://www.daylight.com/dayhtml/doc/theory/theory.smiles.html 

SMILES can be generated from chemical names through use of several different Anaconda packages including RDKit,  Chemical Identity Resolver and PubChemPy.  

SMILES code can then be used to create/convert to a large amount of additional information, including, XYZ data, 2D Images, InChiKey etc. See: 

https://www.rdkit.org/docs/GettingStartedInPython.html 

# 2. InChiKey 

# 3. CCDC Conquest 

Extracting metal complexes: 

Perform a CSD search as usual. Make sure the structures you want to export are ticked. File>Export data as... Select the desired molecular format (e.g. SMILES or mol2). Make sure the Keep heaviest component box is ticked as well as the one molecule per file box. Then save the data. This will export the largest component only, which should be the metal complex. Excluding solvents and counter ions. 

# 4. RDKit 

The latest version of Anaconda install Python 3.8, which doesn't have a compatible rdkit version through 'conda isntall -c rdkit rdkit' yet. Instead, you should install it with: 

```conda create --name rdkit-env python=3.6 ```
```conda activate rdkit-env ```
```conda install -c conda-forge notebook ```
```conda install -c conda-forge nb_conda_kernels ```
```conda install -c rdkit rdkit ```
```conda deactivate ```


The additional commands install jupyter notebook with the environment on your computer. 