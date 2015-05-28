# Running the script
***

## Dependencies

For early versions (at the time of this writing this includes the current version) dependencies are **NOT** automatically installed. Development is currently (as of May 2015) under way to add this functionality to the core script.

### You will need to make sure you have these dependencies installed:
* [bash](http://www.gnu.org/software/bash/) (duh!)
* [Expect](http://sourceforge.net/projects/expect/)
* [ssh-copy-id] (if you're not running on Ubuntu, this functionality may not be installed by default)
On MAC OSX ssh-copy-id can be installed with HomeBrew. Since I am not an expert on HomeBrew, I'll just leave these here for you:
* [HomeBrew](http://brew.sh/)
* [ssh-copy-id](http://stackoverflow.com/questions/25655450/how-do-you-install-ssh-copy-id-on-a-mac)

## First run

1. First, clone, or unzip the most recent stable release from the release section to your home folder (or wherever you prefer).
2. Open the unzipped, or cloned directory (considering this should be done from the terminal, you should `cd autostart-media-*` in whichever directory you chose to place it in.
3. Type `sudo bash sortscriptbuilder.sh` in the terminal, and enter your sudo password.
4. Follow the script, and locate your final script in the output folder you chose.
5. You're Done! 