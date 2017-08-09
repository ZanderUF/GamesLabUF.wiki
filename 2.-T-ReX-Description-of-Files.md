# Description of the files necessary to run T-ReX

Running transient simulations with T-ReX requires pre-processing of specific input and cross section files. 

The necessary files to run a simulation with T-ReX are in the bullet points below:

1.  _input.for_ : this is the initial ‘forward’ input file that is fed into KENO.  It must contain the following in the PARAMETER block set and have the COMPOSITION block removed:
    - npg = 5000 (number of particles per generation) (set to whatever integer you want)
    - nsk = 100 (number of generations skipped) (set to whatever integer you want)
    - gen = 1000 (number of generations)  (set to whatever integer you want)
    - flx = yes (prints out the fluxes)
    - htm = no
    - xsc = 2 	    

2. _input.adj_ : this is the ‘adjoint’ input file.  The input file has identical to input.for.  The only difference is the adj parameter is on in addition to all the others in input.for. It must contain the following in the PARAMETER block set and have the COMPOSITION block removed:
    -npg = 5000 (number of particles per generation) (set to whatever integer you want)
    -nsk = 100 (number of generations skipped) (set to whatever integer you want)
    -gen = 1000 (number of generations)  (set to whatever integer you want)
    -flx = yes (this just prints out the fluxes)
    -htm = no
    -adj = yes (indicates the calculation will be solving the adjoint transport equation)
    -xsc = 2 	    
    	
3. _input_t_ : this is the input file read by ‘T-ReX’ initially.  It contains the transient parameters, like the number of times the point kinetics parameters are updated. A sample input_t and complete set of the options for input_t are in other wiki pages.

4. _volumes_ : this is required typically for large problems and if the volumes are not manually specified in input_t.  This volumes file contains two things, volumes for every region, and the corresponding material number. The volumes file is just a text file that contains the volumes (g/cm^3) followed by the material numbers.  For a volumes file may look like:

        6.7E5
        5.6E4
        1.2E3
        8.9E5
        2
        3
        3
        1

This volumes file contains 4 regions with 3 mixtures.  See the additional page on how to calculate volumes.

5. weights : Copied from SCALE data e.g. in /scale6.1data/weights. If referencing SCALE 6.2 data use _scale.rev03.weights_, but be sure to copy it into your directory as _weights_.

6. _albedos_ : Copied form SCALE data e.g. in /scale6.1data/albedos.  If referencing SCALE 6.2 data, albedos is scale.rev00.albedos, but copy it into your working directory as _albedos_

Typically a simple bash script is made that copies the necessary executable and files into your current working directory. Let's call the bash script run_TRex

7. run_TReX :   This is just a bash script that copies all necessary files and executables into a single working directory.  An example is given below:

         #!/bin/bash
         rm -rf output/ rhovsenergy.out  outfile kenovi kenova mltkeno trex weights albedos cmbflx
         cp /ufrc/goluoglu/itar/zanderm/et621/bin/trex ./trex
         cp  /spec/goluoglu/itar/TDKENO2.0/scale6.1/Linux_x86_64/bin/kenova ./
         cp  /spec/goluoglu/itar/TDKENO2.0/scale6.1/Linux_x86_64/bin/kenovi ./
         cp  /spec/goluoglu/itar/codes/data_scale61/scale.rev01.weights ./weights
         cp  /spec/goluoglu/itar/codes/data_scale61/albedos ./
         cp /ufrc/goluoglu/itar/zanderm/et621/bin/kenova ./kenova_parallel
         cp /ufrc/goluoglu/itar/zanderm/et621/bin/kenovi ./kenovi_parallel
         mkdir html
         ./trex

Some notes on the input files 

Typically you will initially create an input(s) for KENO that contains compositions blocks, which describe the materials in the model.  This composition block is only necessary during the processing of files for T-ReX. You may run these inputs containing the compositions block to generate the cross section files. 

WHEN running T-ReX,  remove the section beginning with READ composition … END composition from both input.adj and input.for 

* This adjoint file is only run once for the initial adjoint case. 

8. _xs_ : corresponds to the adjoint cross section file in the Monte Carlo format. Generating this file may be done in 2 ways.

9. _xsmc_ : corresponds to the first forward cross section in the Monte Carlo format.  This file is generated exactly like ‘xs’, except with the input.for file.

10. _xspmc1_ : This is the first perturbed cross section.  There can be up to $n$ perturbed cross sections, e.g. xspmc1, xspmc2, xspmc3, ... xspmc_n_.   These are generated in the same manner as input.adj.  Typically, this will correspond to some change in the geometry. For instance, for some TREAT experiments, _xspmc1_ refers to the core configuration with the transient rods withdrawn.

