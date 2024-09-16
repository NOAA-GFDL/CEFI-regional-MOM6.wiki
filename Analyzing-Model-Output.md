This page gives an introduction to the COBALT-MOM6 model outputs and provides guidance on utilizing GFDL PPAN along with pre-installed packages to analyze and diagnose model result (WIP)

# Model Output and PPAN.

### PPAN
Post-processing and Analysis, or PPAN for short, is GFDL's onsite High Performance Computing (HPC) cluster for analyzing model output data. This is the site where you will most likely run analysis scripts and generate plots using model data. PPAN is comprised of several file systems, but ones most relevant to analyzing model output are: 

* `/home` - Your home directory, where you will first land when you access PPAN. Backed up, but by default only has a 10 GB storage quota, so be wary of storing large files here, like conda environments. 
* `/work` - A larger, non-backed up scratch space that is likely your best option for writing and running scripts.
* `/archive` - A tape storage system meant to act as a permanent home for large files. Since archive is long term tape storage, **do _not_ run analysis scripts on archive, and make sure to [stage](https://wiki.gfdl.noaa.gov/index.php/File_Systems#Best_practices_for_effective_use_of_our_filesystems_include:) any necessary data off of archive before using it**. 

More information about all of these file systems and PPAN can be found in the Data Storage and Archive section of of the wiki
<!--- TODO: link to Data Storage and Archive section of the wiki -->

### Accessing model output
After a successful model run, `fre` will initially stage the output from the model in the `<archive>` directory defined in your `platforms.xml` file underneath the platform within which you ran the experiment.  The `<archive>` directory will contain a folder name `history` that contains model output in the form of [tarred](https://en.wikipedia.org/wiki/Tar_(computing)) netcdf files. The files will be named by the start of the time period for which they contain data, and the number of history files you have is determined determined by the settings in your diag tables. 
<!--- TODO: The default archive dir is archive, does that mean that fre stages files there automatically if you don't set a different dir in platforms.xml? -->

The `<archive>` directory defined in your `platforms.xml` is only a temporary staging site on Gaea. Ideally, `fre` should move all of the directories within the archive directory to the `/archive/$USER/<archive>` directory on PPAN. `Fre` should furthermore create another directory in this location named `pp` containing model output that has been post processed according to the instructions laid out in the xml. If either of these steps fail, you can manually stage the files to archive and run post processing from there using the `frepp` command. 
<!--- TODO: Perhaps link to Andrew's output stager retry page here? -->

<!--- TODO: be sure to mention that the frequency at which data is recorded is also set in the history file -->
# Post Processing and Analyzing Model Output