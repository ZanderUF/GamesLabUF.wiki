Getting MAMMOTH on local computer (non-INL network)

You need to have a GitLab account, this is just another extension of Git like GitHub

*Note, once you have a GitLab account you need to be added to the mammoth group*

You can email Mark DeHart or Yaqi Wang from INL to be added to the Mammoth group.

Open up a terminal on your local computer.

Most of the instructions are borrowed from http://mooseframework.org/wiki/hpcgitlabconnectivity/

Edit the following file:

    ~/.ssh/config

Add these lines to the config file

    Host hpcgitlab.inl.gov
    User <your hpc user id>
    ProxyCommand nc -x localhost:5555 %h %p
    Host moosebuild.inl.gov
    User <your hpc user id>
    ProxyCommand nc -x localhost:5555 %h %p

Create a tunnel into the HPC environment and leave it running while you require access to GitLab and or MOOSEBuild. If you close this window, you will loose your connection to HPC GitLab / MOOSEBuild:

     ssh -D 5555 <your hpc user id>@hpclogin.inl.gov

Modify socks proxy,  I used safari and provided snapshots of the menus you have to go to.
Basically
	-> Open Safari
	-> Click preferences

![](https://imgur.com/a/TwQdE)

	-> Advanced panel
	-> Click proxies

![](https://imgur.com/a/GCbBf)

	-> modify Socks Proxy to localhost : 5555

Open up Safari (or whatever browser) and go to [www.hpcgitlab.inl.gov](www.hpcgitlab.inl.gov)


You need to setup an ssh key to clone the repository. Instructions on setting up an ssh key may be found here
[https://hpcgitlab.inl.gov/help/ssh/README](https://hpcgitlab.inl.gov/help/ssh/README)

Once you have created the ssh key uou will have to add the ssh key to your GitLab profile.  
Copy the ssh key. You can view the ssh key by typing:

`cat ~/.ssh/id_rsa.pub`

on the terminal while logged into the machine you want to clone to.

Now, go back to Safari or whatever browser to add the ssh key to your profile.
-> Click on your profile icon in the top right corner of the main GitLab page and you should see a drop down menu
-> Then click on 'settings, this should bring you to a new page.
-> On the left hand side of the page click the button 'SSH Keys'
-> Add the ssh key by copying the ssh key text into the appropriate box

Now you should be able to clone git repositories you have access to. 

——————

If you are building on a local machine you'll have to install the build tools - see http://mooseframework.org/getting-started/. 

The following is relevant for installing on INL's HPC

In a terminal login:

    ssh  <your hpc user id>@hpclogin.inl.gov
    ssh  <your hpc user id>@falcon1.inl.gov

Load MOOSE tools with the following command:

    module load use.moose moose-dev-gcc

To build a fresh version in your HPC directory, you can do this:

    mkdir ~/projects
    cd projects
    git clone git@hpcgitlab.inl.gov:idaholab/mammoth.git
    cd mammoth
    git submodule update --init -- ./moose/
    git submodule update --init -- ./rattlesnake/
    export MOOSE_JOBS=4
    ./moose/scripts/update_and_rebuild_libmesh.sh
    make -j4
