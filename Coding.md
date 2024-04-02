# 1. Python

## Installation and setup 

We recommend using Anaconda as a platform for python as it provides easy module installation and environment management as well as several python IDEs. Anaconda is available for Windows, Linux and MacOS at https://www.anaconda.com/. 


Several IDEs are available to write your python code in: 

Jupyter Notebook: Useful for writing and testing code in chunks as well as sharing between users.  

Spyder:  A more traditional IDE for writing python scripts, not compatible with Jupyter notebooks. 

PyCharm: Available separately from anaconda but has conda and github integration as well as compatibilty with traditional python scripts and Jupyter notebooks. Available free for students. 

## Using Anaconda 

From the terminal: 

To create a new environment: 

`conda create --name <name> `


If you require python 2.7 use: 

`conda create --name <name> python=2.7 `

To activate an environment use: 

`conda activate <name> `

To install a package: 

`conda install <package_name>` 

Packages can also be install from the anaconda cloud using: 

`conda install -c <account> <package> for example conda install -c openbabel openbabel `

More in-depth documentation can be seen [here](https://docs.conda.io/projects/conda/en/latest/index.html): 

## Useful modules 

* **matplotlib**: creating graphs 

* **rdkit**: toolkit for cheminformatics 

* **openbabel**: search, convert and analyse chemical data from molecular modelling 

* **pandas**: management of large structured data files 

* **numpy**: complex maths and handling arrays and matricies 

* **scikit-learn**: core machine learning package 

* **scipy**: core package for scientific analysis

## How to use matplotlib 

https://matplotlib.org/3.1.1/api/ 


Guide using Jupyter Notebook: 

Click [here](https://leeds365.sharepoint.com/sites/TEAM-BNGroup/Shared%20Documents/Machine%20learning%20and%20cheminformatics/How%20to%20use%20matplotlib.ipynb).