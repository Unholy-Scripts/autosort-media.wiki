# Frequently Asked Questions

## What does it do?

The core script that the user interacts with gathers the following information from the user:
+ Credentials for the local host, and remote host
+ Directory settings for where to look for files, and where to put them

The core script does **NOT** store any _sensitive_ information anywhere on the local system. Any passwords supplied to the script are stored during the initial run in a script-local variable.

## Why does it require `sudo` (superuser) permissions?

The script utilizes functions in the initial configuration that require superuser privileges to function properly.
Due to the nature of the script, and it's functionality, much of the advanced functionality would fail completely if the script was not run as with `sudo`. 

One of the key functions that requires `sudo` is the ssh tools being used in both the core, and final scripts. When the user chooses to enable files to be remotely transferred, the script generates a **2048 bit** **RSA Key**, creates authorization on both sides, and establishes a connection with the remote host (and subsequently exits). Ultimately, by doing this, the final script can automatically initialize `scp` to send files to the remote host whenever the script is run, without prompting the user for a password. Why is this important? This lets the script be scheduled as a cron job, or scheduled task, ultimately making automation that much more simple.

## Why doesn't your script have "x feature"? 

The script is still in it's infancy. We will get there. If you think that this feature needs to be added to the current work-stream because it would be vital to functionality, drop me an e-mail!