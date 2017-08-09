# Getting Started
The TRansient Reactor Excursion Simulator (T-ReX) is a code that solves the time-dependent transport equation with the explicit representation of delayed neutrons using the Improved Quasi Static (IQS) method.  It does so in a hybrid manner, where the flux shape is found stochastically with the KENO Monte Carlo code and the point kinetics equations are solved deterministically. The following guide describes how to build T-ReX on linux based systems, provides descriptions of setting up the necessary files for running transient simulations, a brief overview of IQS theory is given, and how the theory is applied in T-ReX.

# Distribution of T-ReX
The T-ReX source code is maintained on a private GIT repository hosted on the University of Florida's HiperGator.  Access is controlled via public SSH keys.  To get access to the repository please save your publish SSH key then do the following
1. Create an issue under the Issues panel of this git repository
2. Write a little note about what you are doing, e.g., uploading public SSH key for my new macbook pro.
3. Upload the key
4. Assign this task to ZanderUF

The following method for generating SSH keys is taken from [here](https://git-scm.com/book/en/v2/Git-on-the-Server-Generating-Your-SSH-Public-Key)

First, you should check to make sure you don’t already have a key. By default, a user’s SSH keys are stored in that user’s ~/.ssh directory. You can easily check to see if you have a key already by going to that directory and listing the contents:

     $ cd ~/.ssh 
     $ ls 
     authorized_keys2  id_dsa       known_hosts 
     config            id_dsa.pub

You’re looking for a pair of files named something like id_rsa and a matching file with a .pub extension. The .pub file is your public key, and the other file is your private key. If you don’t have these files (or you don’t even have a .ssh directory), you can create them by running a program called ssh-keygen, which is provided with the SSH package on Linux/Mac systems and comes with Git for Windows:

    $ ssh-keygen
    Generating public/private rsa key pair.
    Enter file in which to save the key (/home/schacon/.ssh/id_rsa):
    Created directory '/home/schacon/.ssh'.
    Enter passphrase (empty for no passphrase):
    Enter same passphrase again:
    Your identification has been saved in /home/schacon/.ssh/id_rsa.
    Your public key has been saved in /home/schacon/.ssh/id_rsa.pub.
    The key fingerprint is:
    d0:82:24:8e:d7:f1:bb:9b:33:53:96:93:49:da:9b:e3 schacon@mylaptop.local

First it confirms where you want to save the key (.ssh/id_rsa), and then it asks twice for a passphrase, which you can leave empty if you don’t want to type a password when you use the key.

Now, each user that does this has to send their public key to you or whoever is administrating the Git server (assuming you’re using an SSH server setup that requires public keys). All they have to do is copy the contents of the .pub file and email it. The public keys look something like this:

    $ cat ~/.ssh/id_rsa.pub
    ssh-rsa AAAAB3NzaC1yc2EAAAABIwAAAQEAklOUpkDHrfHY17SbrmTIpNLTGK9Tjom/BWDSU
    GPl+nafzlHDTYW7hdI4yZ5ew18JH4JW9jbhUFrviQzM7xlELEVf4h9lFX5QVkbPppSwg0cda3
    Pbv7kOdJ/MTyBlWXFCR+HAo3FXRitBqxiX1nKhXpHAZsMciLq8V6RjsNAQwdsdMFvSlVK/7XA
    t3FaoJoAsncM1Q9x5+3V0Ww68/eIFmb1zuUFljQJKprrX88XypNDvjYNby6vw/Pb0rwert/En
    mZ+AW4OZPnTPI89ZPmVMLuayrD2cE86Z/il8b+gw3r3+1nKatmIkjn2so1d01QraTlMqVSsbx
    NrRFi9wrf+M7Q== schacon@mylaptop.local

Note, for EVERY computer you want to use to clone T-ReX you need to have a unique id\_rsa.pub key.  This includes your account on the HiperGator.

## Cloning T-ReX on the HiperGator 
The following instructions are for cloning T-ReX on the HiperGator.  The important part about cloning on the HiperGator is to make sure you are doing so on a development node.  Development nodes are necessary as the T-ReX repository is quite large.

    $ ssh username@hpg2.rc.ufl.edu
    $ ssh dev5
    $ cd /ufrc/goluoglu/itar/username
    $ module add git
    $ git --version
    $ should say version "1.9.0" or something – this is just to verify git is loaded
    $ git clone goluoglu@git.rc.ufl.edu:TDKENO2.0.git
    ***DO keep the "goluoglu” before the @, DO NOT put your username***
    $ should display info about cloning successful

IF not successful, the repo may be too big and requires more memory to clone.
In that case try the following:

    $ module load ufrc
    $ srundev --mem=48gb --time=01:00:00 --nodes=1  --ntasks=4
    $ git clone goluoglu@git.rc.ufl.edu:TDKENO2.0.git

SUCCESS!?
There should be a directory with the files called _TDKENO2.0_

