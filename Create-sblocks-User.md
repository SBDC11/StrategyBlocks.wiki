It is helpful to have an _sblocks_ user on the servers we setup. 

## Ubuntu and SUSE

```sh
# Create new user
$ sudo useradd -m sblocks

# Make accessible via ssh
$ sudo cp -r ~/.ssh/ /home/sblocks/

# Make make password-less sudoer
$ sudo touch /etc/sudoers.d/sblocks
$ sudo echo "sblocks ALL=(ALL) NOPASSWD:ALL" | sudo tee -a /etc/sudoers.d/sblocks
```
[password-less sudo reference](https://askubuntu.com/questions/192050/how-to-run-sudo-command-with-no-password)

