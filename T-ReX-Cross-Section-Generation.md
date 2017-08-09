## Creating Cross Section Files
### Cross section generation with SCALE 6.1.
This is accomplished by running a `dummy’ case of the \emph{input.adj} or \emph{input.for} file *CONTAINING* the material definitions. By `dummy’ case I mean run with only 10 generations and say 20 particles as the actual calculation isn't important, its the cross section processing initiated by CSAS that is.  The input file is run through a CSAS sequence with SCALE.  The first few lines of an input file run through CSAS should look something like:

           `some relevant comment'
            =csas6
            v7-238
            read composition

If the input made with KENO V.a, use =csas5, if KENO-VI, use =csas6.  Note too that \emph{v7-238} means that we are using an ENDF (Evaluated Nuclear Data File) 238 group cross section set.  Depending on the problem you may want to change this.  However, 238 tends to be the most common.

You have to attach the following line to the end of the input file in order to copy back the file from the SCALE temporary directory. Note, this method only works on linux machines.  The same thing is possible on a Mac or Windows machine.  Look at the  SCALE manual for the mapping of these commands between Linux-`whatever' you desire.

            end 
            =shell 
            cp ft14f001 \$RTNDIR/\$root\_name.xsmc 
            end

The CSAS sequence is run by calling the `batch6.1’ command from SCALE6.1/
Example invocation: 
           /path/to/scale6.1/cmds/batch6.1 input.adj

### Cross section generation with SCALE 6.2
Can generate cross sections with SCALE 6.2 in a similar way to 6.1.  
- Prepare the inputs the same as with SCALE 6.1
- The primary difference is you have to call the SCALERTE executable. 
- Instead of putting the commands at the end of the input files to copy back the cross section into the current working directory another option is to save the whole temporary directory created by SCALE. When running the CSAS sequence you can save the temporary directory that SCALE creates, this directory contains the cross section file we want along with additional information.
- On the HPC you should run SCALERTE using a SLURM script.  The line either you will input or put into the SLURM script will look like the following:

Example invocation of SCALERTE on an input file

     /path/bin/scalerte -N 2 -M /host_file -t ./tmpDir input_file.inp

   - -N 2' indicates the that 2 cpus will be used, can change 2 to the desired integer.
   - -M host\_file' : this is the machine or nodefile
   - -t ./tmpDir' : this saves a temporary directory containing all of the files created and processed by SCALERTE. 

    Once SCALERTE has run, enter the tmpDir and copy the ft14001 cross section file to wherever you are building your T-ReX working directory.  Remember to call ft14001 xs,xsmc, or xspmc1, etc., as described previously.
    
### ConvertXS 
A utility for creating AMPX cross sections with user specified data.  Such a utility is useful when creating cross sections for benchmark problems that use 'artificial'  values. ConvertXS is built with SCALE6.2 and the executable is found in the install path where KENO-VI, SCALERTE, etc., are found.

Users create an input file (with the .data extension if following the format below) where all necessary information is provided.    The information specified in this .data file is described by several blocks, each of which will be explained below.

- title : this has to be the first line of the file.  The next line is the title you want to give the problem. Exclamation points indicate a comment.  The comment cannot contain any of the block characters like title, info, energy, and material.
- info : Provide the number of nuclides, number of energy groups, and number of reactions.  The number of nuclides is going to be the number of materials you have in the problem.  The number of energy groups refers to the number of multi-group neutron energy groups you want.  The number of reactions like fission, absorption, the total you want to specify \emph{NOT} including the scattering matrix.  
- energy :  The upper, lower and boundary energies for the problem in eV.
- fthg : This stands for the first thermal group.  Basically, if you had 4 energy groups 4, would be the smallest and the first `thermal' group, thus would be placed in this block.  Remember, neutron groups are opposite, low numbers are high energy, high numbers are low energy (or thermal). 
- material : Specify a material for each of the nuclides given in the `info' block.  If you had 5 nuclides, you would need 5 material blocks.  The numbers after material are arbitrary, only the order in which the materials are listed in the .data file are important.  You could have blocks with _material 1_, _material 47_, _material 8670309_, but KENO would interpret as materials 1, 2, and 3.  just need _material_ first!

The reactions are specified by the reaction id used by SCALE.  Some examples are given in the .data file below.

- 27 : absorption 
- 1452 : \nu\Sigma_f, i.e. the average number of neutrons per fission times the fission cross section
- 18 :  \Sigma_f
- 1 : \Sigma_t
- 1018 : \chi need one per energy group
- 452 : \nu_t, average number of neutrons per fission
- Scattering matrix is the last line, which follows the convention  1 -> 1, 1 -> 2, 2 -> 1, 2\rightarrow2$, which can be interpreted as the probability from 1 to 1, 1 to 2, 1 to 1 and 2 to 2, respectively. This is the case for two groups.
