# Getting Started
The TRansient Reactor Excursion Simulator (T-ReX) is a code that solves the time-dependent transport equation with the explicit representation of delayed neutrons using the Improved Quasi Static (IQS) method.  It does so in a hybrid manner, where the flux shape is found stochastically with the KENO Monte Carlo code and the point kinetics equations are solved deterministically. The following guide describes how to build T-ReX on linux based systems, provides descriptions of setting up the necessary files for running transient simulations, a brief overview of IQS theory is given, and how the theory is applied in T-ReX.

# Distribution of T-ReX
The T-ReX source code is maintained on a private GIT repository hosted on the University of Florida's HiperGator.  Access is controlled via public SSH keys.  To get access to the repository download your publish SSH key and email it to Zander. The following method for generating SSH keys is taken from [here](https://git-scm.com/book/en/v2/Git-on-the-Server-Generating-Your-SSH-Public-Key)

First, you should check to make sure you don’t already have a key. By default, a user’s SSH keys are stored in that user’s ~/.ssh directory. You can easily check to see if you have a key already by going to that directory and listing the contents:

     $ cd ~/.ssh 
     $ ls 
     authorized_keys2  id_dsa       known_hosts 
     config            id_dsa.pub
