> # Contents of INITIALIZE.sh
***

## Basic Info

Purpose: Initialization of the SSL.

Runtime: The first program to run upon download.

## Advanced Info

Stages:

A: SUID - Checks for your UID to be 0 (root).

B: Privilege - Changes the file permission to 755 for all.

C: Move - Moves all of the files to a temporary directory called "Framework"

D: Timestamp - Timestamps who installed the software in the Version.txt file.
