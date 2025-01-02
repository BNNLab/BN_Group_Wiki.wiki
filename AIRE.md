# 1. Introduction to AIRE 

[AIRE](https://arc.leeds.ac.uk/platforms/aire/) is the new University of Leeds High Powered Computing (HPC) service from 2025. It replaces ARC3 and ARC4, with additional resources and capabilities for AI and machine learning.

Other than its much improved capabilities, the most important changes from [ARC] are

* AIRE uses Slurm queuing system, which is much easier to manage.
* AIRE has separate modules for 'cuda' and 'gcc', which can be used with 'module load ###'. The list of available module can be found with 'module avail'. Lastly, attempt to install packages which overlap with existing modules will fail.

The main documentation for users is at https://arcdocs.leeds.ac.uk/aire/welcome.html and all users are recommended to consult it. Only the most essential information to begin using AIRE is included here.

# 2. Accessing AIRE

To access AIRE, you will need to first request access to AIRE at this [link](https://it.leeds.ac.uk/it?id=sc_cat_item&sys_id=4c002dd70f235f00a82247ece1050ebc). Then, you need to raise another IT request for access to rash.leeds.ac.uk, which is the bridge to connect to all university computer, using this [link](https://it.leeds.ac.uk/it?id=sc_cat_item&table=sc_cat_item&sys_id=ce340a771b4f02d041eb404cd34bcbbe&searchTerm=ssh%20gateway).

Currently, the best way to access AIRE is by 'ssh', VPN is not needed. To transfer files to and from AIRE, the protocol is 'scp' instead of 'sftp'. On Windows, [MobaXterm](https://mobaxterm.mobatek.net/) (portable version is available to download) is the simplest tool for the job. On MacOS and Linux, the terminal is the simplest way to connect to AIRE. The instructions are below.

## 2.1 Connecting through a terminal

## 2.2 Connecting through MobaXterm

From a university computer, VPN or on University wifi networks: 

`ssh [username@arc3.leeds.ac.uk](mailto:username@arc3.leeds.ac.uk)`

From off-campus: 

```ssh [username@remote-access.leeds.ac.uk ](mailto:username@remote-access.leeds.ac.uk)
ssh [username@arc3.leeds.ac.uk](mailto:username@arc3.leeds.ac.uk)  

```

