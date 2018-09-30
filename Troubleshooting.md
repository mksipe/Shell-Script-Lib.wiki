> # Troubleshooting and Known Problems.
***

## SSH

There is an issue that is known for ssh to not allow connections on port 22 or 62111 when the script finishes. This is because by default there is no rule to allow connections coming in from 62111. To fix this problem you need to run these commands: 

1. `ufw allow in 62111` - If you know a specific host to allow into your system use `allow in 62111 from (ip address)`

2. `service ssh restart`

3. `ufw enable`
