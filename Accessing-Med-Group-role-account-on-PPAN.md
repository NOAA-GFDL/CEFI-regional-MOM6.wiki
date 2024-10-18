# The MED Group Role Account
The MED group now has a role account on PPAN. This account allows any user with access to it to run commands using a separate gfdl account that is shared by everyone. This is useful for ensuring access to shared tools like python environments without duplicating them across individual user accounts.

To access the MED group role account, Type the following command on PPAN: 
```
sudo su -l role.medgrp
```
`sudo` will then prompt you to enter password: use your RSA token as your sudo password ( both your hidden pin as well as the number that appears on the RSA app). 

If you successfully switch over to the MED group user, your directory should change to `/home/role.medgrp/`. A few things to note about the MED group role account: 
1. The default shell is cshell
2. You now have access to MED group maintained python environments. In particular, the python environment `medpy311` should have most of the packages you need to run diagnostic and analysis scripts, as well as download datasets( you can view the packages contained within this environment [here](https://github.com/uwagura/ocean-python/blob/dev/med/med_py311.yml)) . You can activate this environment by running the following commands
```
module load miniforge
conda activate medpy311
```
If you would like to test the role account and the medpy311 python environment, feel free to follow there instructions in the [diagnostics section](https://github.com/NOAA-GFDL/CEFI-regional-MOM6/wiki/Analyzing-Model-Output#diagnostics) of the Analyzing Model page to run MED maintained diagnostics using the role account. 

When you are done using the role account, type `exit` to return to your regular user account.
