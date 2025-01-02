# 1. Introduction to AIRE 

[AIRE](https://arc.leeds.ac.uk/platforms/aire/) is the new University of Leeds High Powered Computing (HPC) service from 2025. It replaces ARC3 and ARC4, with additional resources and capabilities for AI and machine learning. 

Other than its much improved capabilities, the most important change from [ARC] is that AIRE uses Slurm queuing system, which is much easier to manage.

# 2. Accessing AIRE

Currently, the best way to access AIRE is by 'ssh', VPN is not needed. To transfer files to and from AIRE, the protocol is 'scp' instead of 'sftp'. On Windows, [MobaXterm](https://mobaxterm.mobatek.net/) (portable version is available to download) is the simplest tool for the job. On MacOS and Linux, the terminal is the simplest way to connect to AIRE. The instructions are below.

## 2.1 Connecting through a terminal

## 2.2 Connecting through MobaXterm

From a university computer, VPN or on University wifi networks: 

`ssh [username@arc3.leeds.ac.uk](mailto:username@arc3.leeds.ac.uk)`

From off-campus: 

```ssh [username@remote-access.leeds.ac.uk ](mailto:username@remote-access.leeds.ac.uk)
ssh [username@arc3.leeds.ac.uk](mailto:username@arc3.leeds.ac.uk)  

```

