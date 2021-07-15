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
```

Next we will add IOG's caches to Nix to speed up our development significantly by using their build artifacts. This is very important and means the difference between 3+ hours and less than 10 minutes!

....
##Check out Week01 Plutus code
Find the tag of the Week01 in the cabal.project below.
https://github.com/input-output-hk/plutus-pioneer-program/blob/main/code/week01/cabal.project

tag: ea0ca4e9f9821a9dbfc5255fa0f42b6f2b3887c4

Checkout Week01 code and built it. 
```
git checkout ea0ca4e9f9821a9dbfc5255fa0f42b6f2b3887c4
nix build -f default.nix plutus.haskell.packages.plutus-core
```
Follow the instruction from lecturer note week1
https://docs.plutus-community.com/docs/lectures/Lecture1.html

Running Plutus Playground Manually. Open 2 Terminal Window.

Terminal Window 1
```
cd plutus
nix-shell
cd plutus-playground-server
plutus-playground-server
```

Terminal Window 2
```
cd plutus
nix-shell
cd plutus-playground-client
npm run start
```
