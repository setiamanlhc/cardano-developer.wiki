Installation is copy from
https://docs.plutus-community.com/docs/setup/Ubuntu.html

# Install pre-requisites

## Install curl

```
sudo sh -c 'apt update && apt install curl'
```

## Install Nix

```
sh <(curl -L https://nixos.org/nix/install) --no-daemon
```

The installer should create the /nix directory for you with the proper permissions. When it's done you will see

```
Installation finished!  To ensure that the necessary environment
variables are set, either log in again, or type

  . /home/<youruser>/.nix-profile/etc/profile.d/nix.sh
```
Check if an entry is added in ~/.profile
```
nano ~/.profile
``

Next we will add IOG's caches to Nix to speed up our development significantly by using their build artifacts. This is very important and means the difference between 3+ hours and less than 10 minutes!

```


