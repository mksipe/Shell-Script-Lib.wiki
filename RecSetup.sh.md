> # Contents of RecSetup.sh
***

# Basic Info

Purpose: The Recommended startup sequence for hardening your Linux system.

Runtime: After Initializing, Anytime.

# Advanced Info

Stages: 

A: Updates system packages and installs required packages.

B: Runs premade scripts.

1: Will look to see if a certain service is already installed and if so then it will try to harden it. If not then it will ignore it.

2. If it cannot install a certain package or harden it, then it will return an error message.

C: Cleans system of unneeded packages.

D: Sets user privilege on the / directory.

---

> ### Disclaimer
---
This script not meant to be used by people who have not been trained to use this program and is not recommended to people who don't know what this is. If you are interested in using this script contact me. Otherwise here is some important information regarding the status of the script. This is not meant to be entirely used by professional personnel. It was designed to help prevent intrusion though there is never a guarantee of how this could ensure that. This script may return a lot of error messages based on the system you are using. If it is not Debian or Ubuntu that is why. This has not been tested by a professional ethical hacking group such as rapid7 or backtrack so I cannot guarantee anything to prove at a maximum that it will protect you. To reiterate what I'm trying to say is that this is just my recommended settings for a computer that may be a target to a hacker or some form of cybercrime. And as stated before this has not been professionally tested as it is open source and could cause problems later on if not upkept. Thank you for understanding.

---