> # Contents of Backup.sh
***

## Basic Info

Purpose: To create a backup of your current system

Runtime: On-demand

## Advanced Info 

Stages:

A: Variables- First part of the script is creating variables and displaying that the system is backing up.

B: Directory- Creates a directory to backup the files to.

C: Destination- Adds a variable to show where the backups will be stored.

D: File Name- Sets up the file's name to the date, day and hostname.

E: Status- Prints the status message showing the files that are being backed up and where they are being backed up.

F: Start- Starts copying and compressing files using tar.

G: Status- Prints second status message after compression is complete.

H: Logs- Sets the backup program to run daily and prints log message.