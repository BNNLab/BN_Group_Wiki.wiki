# 1. SMILES code 

SMILES (Simplified Molecular Input Line Entry System) code is a chemical notation which can be used to represent the chemical structure of a variety of molecules and complexes in a format which is readable in a large amount of computer software. Generic SMILES are simple representations and contain information on both atoms and bonds, isomeric SMILES also contain information on isotopic and chiral specifications.  

Any non-hydrogen atoms is specified in the code with single, double, triple, and aromatic bonds are represented by the symbols -, =, #, and :, respectively. For more information on understanding he structure of SMILES code see: 

https://www.daylight.com/dayhtml/doc/theory/theory.smiles.html 

SMILES can be generated from chemical names through use of several different Anaconda packages including RDKit,  Chemical Identity Resolver, PubChemPy and Pybel (OpenBabel).  

SMILES code can then be used to create/convert to a large amount of additional information, including, XYZ data, 2D Images, InChiKey etc. See: 

https://www.rdkit.org/docs/GettingStartedInPython.html 

# 2. InChiKey 
InChiKeys are string representations of molecules, the important thing about InChiKeys is that they produce a unique string for each molecule, meaning they are useful for identifying unique molecules or indexing databases.

# 3. CCDC Conquest 

Extracting metal complexes: 

Perform a CSD search as usual. Make sure the structures you want to export are ticked. File>Export data as... Select the desired molecular format (e.g. SMILES or mol2). Make sure the Keep heaviest component box is ticked as well as the one molecule per file box. Then save the data. This will export the largest component only, which should be the metal complex. Excluding solvents and counter ions. 

# 4. RDKit  

The best way to use RDKit is through Anaconda. You can create a conda environment with the RDKit Python package installed in a few lines of code. Simply open up a terminal/command prompt (Windows button and type "cmd," then press enter), ensure that Anaconda is activated by typing:  

```bash
conda activate
```

If Conda is installed properly, you should see the text (base) before the directory address. It is not recommended to use the base environment for working. Instead, you should create a new environment. To initiate this, use the keyword create followed by the --name or -n flag, then specify the environment name, e.g., "MChem_env". If you need a specific Python version (lower than the latest available), you can specify it using the "python=" (e.g. --python=3.8) flag. Additionally, if certain channels (repositories) are required, such as conda-forge for RDKit, you can specify them using the -c flag.

The full command to create a conda environment named MChem_env with the latest Python version and RDKit installed is:

```bash
conda create -n MChem_env -c conda-forge rdkit
```
To activate the newly created environment, use:

```bash
conda activate MChem_env
```

Once inside the environment, you can verify that RDKit is installed by opening Python and running:

```python
from rdkit import Chem
print(Chem.MolFromSmiles("CCO"))
```

If RDKit is installed correctly, this command should return a valid molecular object rather than None.

For more information on RDKit and its functionalities, visit the [official documentation](https://www.rdkit.org/docs/GettingStartedInPython.html), with a more in-depth guide on set-up [here](https://depth-first.com/articles/2020/08/17/getting-started-rdkit-and-jupyter/).

The RDKit [blog](https://greglandrum.github.io/rdkit-blog/about.html) is also a useful source of information for newer RDKit functions such as fingerprint generators.
