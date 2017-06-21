It is helpful to have an _sblocks_ user on the servers we setup. 

## Ubuntu

```sh
# Create new user
$ sudo useradd -m sblocks

# Make accessible via ssh
$ sudo cp -r ~/.ssh/ /home/sblocks/

# Change permissions of new .ssh folder
$ sudo chown -R sblocks:sblocks /home/sblocks/.ssh/

# Make make password-less sudoer
$ sudo touch /etc/sudoers.d/sblocks
$ sudo echo "sblocks ALL=(ALL) NOPASSWD:ALL" | sudo tee -a /etc/sudoers.d/sblocks
```
[_password-less sudo reference_](https://askubuntu.com/questions/192050/how-to-run-sudo-command-with-no-password)

## SUSE

Same as above except changing permissions is

```sh
# Change permissions of new .ssh folder
$ sudo chown -R sblocks:users /home/sblocks/.ssh/
```

