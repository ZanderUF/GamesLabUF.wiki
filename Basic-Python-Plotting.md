Honestly, there are like 50 million guides on Python so the following may be of minimal use.  Might be a good place for keywords to Google more in depth if this is confusing. 

The simplest way to get started is to obtain Canopy

This is easy because it comes with a GUI package manager and with Numpy, Matplotlib, Sciplot
[https://www.enthought.com/products/canopy/ ](https://www.enthought.com/products/canopy/ )
Numpy, Matplotlib, Sciplot are all libraries from Python that are super useful for analysis and plotting.  Say goodbye to Matlab!

** Get academic account to get full access (Use .edu email)
OR

If you are brave you can get Python 'manually' and install it on your system.  You likely already have some version installed.  You may still need to get Numpy, Matplotlib, Sciplot, etc. if you want to make fun plots.
(I would go with Python version 2.7, 3+ is different and has less support)
- https://www.python.org/download/releases/2.7/ 
- http://www.numpy.org/ just get the latest compatible with Python 2
- http://www.scipy.org/ just get the latest compatible with Python 2
- http://matplotlib.org/downloads.html just get the latest compatible with Python 2

This can be done simply to with a package manager like 'pip' or 'brew' on mac.  On Linux this is 'yum' or something like that depending on your distribution.

Use your favorite Text editor to edit files
- Sublime
- Vim
- Canopy has a built in text editor

For plotting the rhovsenergy.out data produced by T-ReX a useful template can be found at the following GitHub repo
[https://github.com/ZanderUF/Plotting-with-Python.git](https://github.com/ZanderUF/Plotting-with-Python.git)

Can clone via command line

    git clone https://github.com/ZanderUF/Plotting-with-Python.git

clones into your current directory

Cloning from web browser: go to URL [https://github.com/ZanderUF/Plotting-with-Python.git](https://github.com/ZanderUF/Plotting-with-Python.git) and Click button on right side that says 'clone into
desktop'.

Run Python how ever you like:
From the command line, this may look like

     python plt_cmdline_args.py

In Canopy’s editor, you can click the “play” button in the top to run.
Requires the python “kernel” to be running or it will complain
Kernel running is indicated by the space ship looking thing being opened.