# 1. Software 

* MOPAC2016 

* xtb 

* anaconda 

* cuda 

* Quantum Espresso 

# 2. Intro/logging in 

All instructions on accessing the workstation and the software can be found here: https://leeds365.sharepoint.com/:f:/r/sites/TEAM-BNGroup/Shared%20Documents/General/chm-lin4276?csf=1&web=1&e=AzRfFh 

# 3. Running Jobs in the background 

For longer jobs, it is not advisable to run a program from terminal as your computer must stay connected to the remote server for the duration. 

[Nohup program](https://man7.org/linux/man-pages/man1/nohup.1.html) allows execution of code that will run to complete even after you've logged out of the workstation. 

Place the commands to run the program in a .sh file e.g. "job.sh" 

Run the following code: 

`nohup sh job.sh & `

The output from the job will appear in the same directory in a file called "nohup.out" 

Many other options are available! 

# 3. MOPAC permission