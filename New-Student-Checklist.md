# Information for students new to the group. 

This page contains a checklist of accounts to get and a description of resources available.  Additionally, there are a series of online classes to become acquainted with the tools and related background material to be a productive member of the group. 

## Administrative Checklist
These are in order of priority.

1. Get access to export controlled software by going [here](https://rsicc.ornl.gov/CustomerService.aspx)
    - If you have not used RSICC before you need to register.
    - Once registered, put in a request for software. Request the following software packages:
        * SCALE 6.2.1 (or higher version if available)
        * MCNP6.1/MCNP5/MCNPX-EXE (or higher version if available)
        * SERPENT (then talk to Jaakko about getting Serpent 2.1.**, where ** = latest version)
    - Be sure to request the source code for SCALE, but you will only need the executable versions (EXE) for SERPENT and MCNP
    - When asked for specific end use information use something similar to:
        >I am (a/an graduate/undergraduate) student working on software development for the University of Florida's time-dependent neutron transport code T-ReX. T-ReX is dependent on SCALE, so I require the source code to be able to work on it. I will be simulating transient experiments from the Transient Reactor Test Facility (TREAT), using T-ReX to assess the sensitivity of these transient results to various input parameters. I will also run the same simulations using MCNP and SERPENT to compare the results. The results will be published as ANS transactions as well as journal articles where appropriate.
    - Note, you will receive confirmation via email that your 'request' has been turned in.  Later you will receive confirmation that you have been approved.  After approval, the software will be mailed to the physical address you specified.  In the mean time you can get access to versions of this software installed on our machines, just forward the approval confirmation email (not the 'request' email) to Dr. Goluoglu and Zander.  

2. Take Export Control training online.  After you complete the training you can proceed to the next steps.  For info on export control training please email Dr. Goluoglu.

3. Get keys to the student offices in NSC 232 and 317.  To get keys go to [here](http://support.mse.ufl.edu/services/request-keys/) and fill out the form.  Under the Professor drop down put _Sedat Goluoglu_.

4. Get an account to access the HiperGator by going [here](https://www.rc.ufl.edu/access/account-request/).  For sponsor, select _Sedat Goluoglu_. 

5. (OPTIONAL)  If you are planning on doing T-ReX development work you should an account on Skynet, the group's local cluster.  More information about Skynet is at the bottom of this page  Please come by office 232 to get an account set up.  

6. (OPTIONAL) Get an account on an iMac (just 1) you wish to work on in one of the two offices.  Please contact Zander to get this setup.  iMac accounts will have to get setup in person. Note, for the Windows machines you do not need a different account, you can just log on with your UF Gatorlink credentials. 

7. Get access to the group's 'Sharepoint'. This has a lot of articles and related documentation that may be more sensitive and therefore cannot be on this wiki. To access the Sharepoint go to this link [this link](https://uflorida.sharepoint.com/sites/eng/mse/goluoglu/).  If you cannot get access to this page please email
 support@mse.ufl.edu and ask for permission access Dr. Goluoglu's sharepoint account, cc goluoglu@mse.ufl.edu to expedite this process.

8. Get an account for our Teamwork site. [https://gameslab.teamwork.com/](https://gameslab.teamwork.com/) Ask Dr. Goluoglu to create you an account.  The Teamwork site is used to keep track of assignments and collaborate with others in the group.

9. Create a Slack account.  Slack is used for instant messaging and is useful for quick messages that may be less suited to emails.  [https://games-lab.slack.com/](https://games-lab.slack.com/)  Email Zander for an account. 

10. Group website.  If you would like to have a picture and blurb about you on our group  [http://goluogluresearch.com/group.html](http://goluogluresearch.com/group.html) wesbite, email Zander

## Background tools and material
Just like in an experimental laboratory, to be a successful member of the group you must be able to use the tools available in our computational environment. Namely, being able to interact with Linux, having some comfort using the command line, programming at some level, and performing data analysis.

Learning how to use the command line and related computational tools requires practice and perseverance. Additionally, understanding some of the theoretical constructs behind what various codes are doing is imperative if you are to interpret the data produced via simulation.  

The listed items should be investigated if you are unfamiliar with a topic. The expected knowledge obtained through these exercises are listed in bullet points after each numbered task.  You do not need to be a complete expert but at least have the ability to know where to find answers when you are stuck.  Additionally, there are various training classes offered in person on campus by people at the HiperGator, a schedule of which can be found here [here](https://help.rc.ufl.edu/doc/Training).

Note, completing the classes in the links below is optional, they are there for reference and to build your own knowledge.

1. Linux Command Line Basics. If you are unfamiliar with Linux and the command line please consider going through the Udacity course to your satisfaction [Linux Course](https://www.udacity.com/course/linux-command-line-basics--ud595).  For an alternative, there is a training presented by some of the people at the HPG [UF Linux Training](https://training.it.ufl.edu/training/items/intro-to-linux-command-line.html). There is a ton of information out there on Linux, most of which can be found with a google search.  Expected knowledge:
    - You should be able to navigate through a file system using the command line interface.
    - Know how to copy files from a local computer to a remote one. E.g. from a computer in the office to skynet.
    - Perform basic edits of a text file with a command line editor.  Possible editors are VIM, emacs, nano.  
    - Remotely log into a cluster using ssh.  

2. Introduction to the HiperGator. Please complete the following training to become acquainted with the HiperGator [Intro to HiperGator](https://training.it.ufl.edu/training/items/introduction-to-research-computing-and-hipergator.html).
    - Know how to transfer files to the HiperGator
    - Have a basic understanding of how to submit a job with a SLURM script.
    - Know how to load compilers with the module system.
    - Know how to setup a development session.
    - Know where the [HiperGator wiki](https://help.rc.ufl.edu/doc/Getting_Started) page is in case you forget things, 

3. Understanding Version Control with Git. Git is most useful for those using T-ReX or developing T-ReX. This class is optional but the first part of it might be worthwhile [Git Course](https://www.udacity.com/course/version-control-with-git--ud123).  A good cheat sheet is available [here](http://git.huit.harvard.edu/guide/)
    - Make sure git is installed on the computer you plan on working on.
    - Know how to 'clone' a repository. 
    - Know how to add, commit, and push to a git repository. 

4. (OPTIONAL) If you have no programming experience, check out this Introduction to Python class. It is a reasonable way to get your hands dirty with minimal effort [Python Class](https://www.coursera.org/learn/python).
    - Know how to print things to a screen and declare variables.
    - Understand the tab requirements for Python
    - Know what conditional statements are, e.g. 'if' 'else' and how to use them on a basic level.
    - Know what a 'for' and 'while' loop are
    - Understand the difference in data types, e.g. integer, float, array, string

5. (OPTIONAL)  Fortran 90. [Quick Fortran 90 Intro](http://www.chem.ucl.ac.uk/resources/history/people/vanmourik/images/Fortran%2095-manual.pdf) Most necessary if you plan on editing any T-ReX source code.
    - Know how to declare variables.
    - Understand the difference in variable types, e.g. integer, float, array(multidimensional), character
    - Know how to compile a program.
    - Know how to write a function.
    - Know how variables are passed between different modules. 
    - Understand the difference in data types, e.g. integer, float, array, string


## Description of computational resources

1. HiperGator (HPG): The HPG is a supercomputer located at the University of Florida.  Our group has guaranteed time allocated for running jobs on this computer.  Many of our tools run best on the HPG and it is something you must get acquainted with.  For help, and additional information you can go to the [HPG WIKI](https://help.rc.ufl.edu/doc/UFRC_Help_and_Documentation)

2. Skynet: This is a 32 2.6 GHz core Linux cluster running Redhat 6 that only members of our group have access to.  It is typically used for testing and running short term jobs.  Additionally, it has 3 graphics cards, 2 NVIDIA Quadros and 1 Tesla K20. 

3. Office iMacs: There are several 27" iMacs in each of the two offices. These have 3Tb Fusion HDs and an i7 processor with 32Gb of ram.  Most are running the latest version of OSX.  

4. Office Windows Dell Computers: There are several Windows machines available.  To login simply use your UF Gatorlink credentials. 

5.  We have two Dell laptops with Windows installed on each.  These are primarily used for group meetings but if you need to use on travel or something else just inquire with Dr. Goluoglu.

6.  If there is something else you need please ask!