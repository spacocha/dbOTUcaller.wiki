### Install the proper python modules and accessory programs

a. python/2.7.3 (version 2.7 matters)

b. numpy (version 1.5.1 works)

c. biopython (version 1.5.9 works)

d. r (version 2.15.3 works)

e. rpy2 (version 2.3.6 works)

i. git (it's ok to not have git, but using git makes it easier to get changes and updates)

j. Commonly, a system administrator will be able to install these and make them available. Some times this requires additional steps ("module add python/2.7.3" before running, etc.)

### Test by trying to call each of the different commands, by starting python and trying to import

a. In python, "import rpy2" and if it fails, you have not set up python correctly

b. Check functionality with "python ~/path_to_file/dbOTUcaller.py --help" which should provide a list of command line options. If not, something is not working properly.


