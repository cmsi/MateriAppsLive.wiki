# MateriApps LIVE! / Getting Started

\[English/[日本語](https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted)\]

The latest version of this document is available at https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted-en.

1. [Installed Applications](ApplicationsAndTools-en)
2. [How to run MateriApps LIVE!](#boot)
3. [How to use MateriApps LIVE! Applications](#usage)

CAUTION: Please follow the procedures written in the section "[2. How to run MateriApps LIVE!](#boot)". Incorrect procedures may damage your operation system.

## <a name="boot"></a>2. How to run MateriApps LIVE!

In the followings, we explain the way to boot MateriApps LIVE! from USB stick. Please refer to [MteriApps LIVE! OVA version](https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-ova), for the usage of MateriApps LIVE! OVA version in VirtualBox.

1. Insert the MateriApps LIVE! USB into a USB port after power of your computer is turned off.

   ![boot](GettingStarted-boot1.jpg)

2. Open a boot device menu. 
    * A method for opening the boot device menu depends on your computational environment. Usually, the boot device menu opens by pressing a F2 or F12 button during startup of your computer.
    * For Mac OS X, the boot device menu opens by pressing [option (Alt)] key.
    * For some models of Mac machines or versions of Mac OS X, there is a known problem that the boot menu does not open even by pressing [option (Alt)] key. For more information, please access to the following website:  [https://github.com/cmsi/MateriAppsLive/wiki/KnownProblems](https://github.com/cmsi/MateriAppsLive/wiki/KnownProblems), [https://github.com/cmsi/MateriAppsLive/wiki/MacBook](https://github.com/cmsi/MateriAppsLive/wiki/MacBook).  
When you find other problems, please report the environment of your machine (models, and versions of the Mac OS) to us.

3. Select and launch the USB memory in the list of the boot devices.
4. Select [Live (amd64 LANG=en KBD=us)] in the start screen and press the [Enter] key.
   * __CAUTION: DO NOT select [Install, Graphical install] in [Advanced options]. This procedure deletes all data in your HDD and overwrites Debian Linux onto your operation system.__

   ![boot](GettingStarted-boot2.jpg)

5. Debian/GNU Linux starts in a few minutes, and the desktop screen appears.
6. Select [Accessories]-[LXTerminal] from the menu bar at the lower-left corner of the desktop.

   ![boot](GettingStarted-boot4.jpg)

7. The applications is started on this terminal.

   ![boot](GettingStarted-boot5.jpg)

8. To shut down MateriApps LIVE!., press the red button which is located at the lower-right corner of the desktop and select [Shutdown]. You can keep your data files saved in the home directory, and can use them also in the next time you launch the system. The files are stored in the USB memory.

## <a name="usage"></a>3. Information of each application

Directions for use the applications on MaterApps LIVE! is available at [MateriApps LIVE! Wiki](https://github.com/cmsi/MateriAppsLive/wiki). For more detailed information, please refer to the MateriApps page of each application. In this document, we explain how to run [AkaiKKR](#akaikkr), [ALPS](#alps), [BSA](#bsa), [ERmod](#ermod), [feram](#feram), [Gromacs](#gromacs), [HPhi](#hphi), [mVMC](#mvmc), [OpenMX](#openmx), [SMASH](#smash), [xTAPP & TAPIOCA](#xtapp).

### <a name="akaikkr"></a>AkaiKKR (formerly called Machikaneyama2002)

1. Example (Co)
    1. Copy /usr/share/akaikkr/in.

            cp -rp /usr/share/akaikkr/in .
    2. Make out and data directories

            mkdir out data
    3. Run AkaiKKR

            specx < in/co

For more detailed information, please look at "[AkaiKKR Information](https://github.com/cmsi/MateriAppsLive/wiki/AkaiKKR)" in MateriApp LIVE! wiki.

### <a name="alps"></a>ALPS

1. Tutorials: Sample files are available in /usr/share/alps/tutorials
2. Example ([Tutorial MC-02 Calculating magnetic susceptibilities by the classical MC and looper QMC codes](http://alps.comp-phys.org/mediawiki/index.php/ALPS_2_Tutorials:Overview))
    1. Copy tutorial files
    
            cp -rp /usr/share/alps/tutorials/mc-02-susceptibilities $HOME
            cd $HOME/mc-02-susceptibilities
    2. Execute Python scripts

            python tutorial2a.py
            python tutorial2b.py
            python tutorial2c.py
            python tutorial2d.py
            python tutorial2full.py

       At the end of each Python script, calculation results will be plotted.  The Python scripts finishes after closing the window by clicking the top-right 'X' mark. By executing the last script, all the results will be plotted in one figure.

       ![boot](GettingStarted-alps.jpg)

For more detailed information, please look at "[ALPS Information](https://github.com/cmsi/MateriAppsLive/wiki/ALPS)" in MateriApp LIVE! wiki.

### <a name="bsa"></a>BSA

1. Tutorials: Sample files are available in /usr/share/bsa/Sample
2. Example

        $ new_bfss /usr/share/bsa/Sample/Ising-square-Binder.dat 1 0.42 1 0.9 1 0.1 > test.op 2>test.log
        $ new_bfss -c /usr/share/bsa/Sample/Ising-square-Binder.dat 1 0.42 1 0.9 1 0.1 > test_mc.op 2>test_mc.log

For more detailed information, please look at [BSA Official Page](http://kenjiharada.github.io/BSA/index_cc2.html).

### <a name="dsqss"></a>DSQSS

1. [How to run](https://github.com/qmc/dsqss/wiki/%E5%AE%9F%E8%A1%8C%E6%96%B9%E6%B3%95) and [Examples](https://github.com/qmc/dsqss/wiki/%E8%A8%88%E7%AE%97%E4%BE%8B) are available (in Japanese) in the DSQSS official wiki.
2. For the simplest example, perform directed loop algorithm for S=1/2 antiferromagnetic Heisenberg dimer.

    1. Set up (local) Hamiltonian 
        * S=1/2, J=-0.5 (antiferro), H=0 (zero field)
        * Due to the periodic boundary condition, let the interaction J be -0.5 instead of -1.0.

                $ hamgen_H 1 -0.5 0.0
                $ dla_alg
    
    2. Set up lattice (including inverse temperature)
        * D=1, L=2, beta=10.0

                $ lattgene 1 2 10.0
    
    3. Copy an input file from `/usr/share/dsqss/samples/manual_run/qmc.inp.org`

                $ cp /usr/share/dsqss/samples/manual_run/qmc.inp.org qmc.inp
    
    4. Perfome simulation

            $ dla qmc.inp
    
    5. Check calculated energy per site
        * Expectation value and statistical error will be obtained
    
                $ grep ene sample.log.000

For more detailed information, please look at "[DSQSS Information](https://github.com/cmsi/MateriAppsLive/wiki/DSQSS)" in MateriApp LIVE! wiki.

### <a name="ERmod"></a>ERmod

1. Tutorial: Sample files are available in /usr/share/ermod/example/gromacs.

2. In the following example, the solvation free energy of ethanol in water is calculated from sample configuration files of GROMACS.
   1. Create a working directory and copy a set of input files into the directory
   
            mkdir ermod
            cp -r /usr/share/ermod/example/gromacs/* ermod
            cd ermod
   2. Execute a command "gen_structure".

             /usr/share/ermod/tools/gromacs/gen_structure --top etohsolution.top

       User is asked which molecule is the solute. In the example case, ethanol is the solute, so you should type "Ethanol". You can find new directories named "soln" and "refs".
   3. Calculate an energy distribution function between solute and solvent from the MD trajectory in solution system (including ethanol and water).
   
            cd soln
            /usr/share/ermod/tools/gromacs/gen_input --traj ../solution_run.xtc --log ../solution_run.log
            ermod

   4. A set of structures derived from the MD trajectory in solute system (only ethanol in vacuum) inserts into the snapshots (coordinates) of MD trajectory in solvent system (only water).

            cd ../refs
            /usr/share/ermod/tools/gromacs/gen_input --traj ../solvent_run.xtc --log ../solvent_run.log --flexible ../solute_run.xtc
            ermod

       User obtains an energy distribution function from the insertion operation. Please note that the calculation on this step needs a little time to finish. If user wants to accelerate the calculation, add an option of "maxins=100" (the number is set arbitrarily) in "parameters_er". This option represents the number of solute insertions per one snapshot of solvent trajectory (the default number is 1000). If user reduces this number, the calculaton finishes faster, but the result is less accuracy.
   5. Calculate the solvation free energy. (The last line of output is the final estimate of the solvation free energy.)

            cd ..
            slvfe

For more detailed information, tutorial, and theory, please refer to http://sourceforge.net/p/ermod/wiki/Home/.

### <a name="fearm"></a>feram

feram is a fast molecular dynamics (MD) simulator for ferroelectrics.  More information is available at feram homepage http://loto.sourceforge.net/feram/.

1. Examples are provided in /usr/share/feram/example/.
2. `feram` command is placed in the search path. It can be executed as `feram foo123.feram` in LXTerminal.
3. Example (hysteresis loop will be drawn after simulation for tens of minutes)

        cp -a /usr/share/feram/example/27example-BaTiO3-new-param-E_wave .
        cd 27example-BaTiO3-new-param-E_wave
        feram 360cos.feram 360sin.feram
        ./hysteresis.gp
        evince hysteresis.eps

### <a name="gromacs"></a>Gromacs

1. Tutorial: Sample files are available in /usr/share/gromacs/tutor.
2. Example

   In the following example, we will execute molecular dynamics simulation on a peptide molecule in water solvent by turns; 1) making a structure file, 2) introducing water solvent, 3) energy minimization calculations, 4) molecular dynamics simulation on water molecules with fixing the peptide molecule, 5) molecular dynamics simulation of the peptide molecule in water solvent, 6) visualization of simulation result using ngmx, the visualization software containing in GROMACS. 
   
   1. Make an executing directory and copy the input files.
   
            mkdir gromacs
            cp -r /usr/share/gromacs/tutor/* gromacs
            cd gromacs/gmxdemo
            chmod +x demo
   2. Execute the demo script.
   
            ./demo
          
      The structure data of peptide is in cpeptide.pdb that is placed on the same directory. Information about commands used in each step of calculation is available by opening the demo script by a text editor. After starting up the demo script, push the Enter key following the examination on the terminal. Finally, the visualization software ngmx will display. 

   3. Operate the visualization software ngmx.

      After ngmx starts up, check the “Protein” on the popping dialog box and click the OK button. The boundary of the system and the calculated peptide molecule will display. Choose “Animate” inside “Display” menu on the upper menu bar. A dialog box will display on the bottom of the window. Click ">>" button and you will watch the move of the peptide molecule.

### <a name="hphi"></a>HPhi

1. Tutorials: Sample files are available in /usr/share/hphi/samples
2. Example: Solve antiferromagnetic S=1/2 Heisenberg chain by the Lanczos method

        $ cp -rp /usr/share/hphi/samples/Standard/Spin/HeisenbergChain .
        $ cd HeisenbergChain
        $ HPhi -s StdFace.def

For more detailed information, please look at [MateriApps HPhi Page](http://ma.cms-initiative.jp/ja/listapps/hphi).

### <a name="mvmc"></a>mVMC

1. Tutorials: Sample files are available in /usr/share/mvmc/sample
2. Example: Antiferromagnetic S=1/2 Heisenberg chain

        $ cp -rp /usr/share/mvmc/sample/Standard/Spin/HeisenbergChain .
        $ cd HeisenbergChain
        $ vmc -s StdFace.def

For more detailed information, please look at [MateriApps mVMC Page](http://ma.cms-initiative.jp/ja/listapps/mvmc).

### <a name="openmx"></a>OpenMX

1. Tutorial: Sample files are available in /usr/share/openmx/work/.
2. Example

   1. Make a directory for execution and copy an input file
   
            mkdir openmx
            cp /usr/share/openmx/work/Methane.dat openmx
            cd openmx
   2. Run OpenMX
   
            openmx Methane.dat
          
   3. Check of execution results

      Please compare the results with those on http://www.openmx-square.org/openmx_man3.7/node16.html.

### <a name="smash"></a>SMASH

1. Tutorial: Sample files are available in /usr/share/smash/example.

2. Example

   In the following example, the Hartree-Fock energy calculation of Anthracene (C14H10) with the 6-31G basis set and the visualization of its HOMO and LUMO are performed. The smash-vtk-generator file attached in SMASH and open source software ParaView are required for visualization.

   1. Generate a directory for execution and copy the input file.

            mkdir smash
            cd smash
            cp /usr/share/smash/example/anthracene.inp .
   2. Exectute SMASH.

            smash < anthracene.inp > anthracene.out
      After the execution, two files are generated, the output file "anthracene.out" and the checkpoint file "anthracene.chk". The output file can be seen as a text file, which shows the computational conditions, atomic coordinates, basis functions, SCF processes, MO energies, and MO coefficients.

  3. Generate vtk files for HOMO and LUMO (anthracene-HOMO.vtk and anthracene-LUMO.vtk).

            smash-vtk-generator anthracene.chk anthracene-HOMO.vtk MO HOMO
            smash-vtk-generator anthracene.chk anthracene-LUMO.vtk MO LUMO
  4. Start Parview Viewer from the bottom right menu.
  5. Select Load State from File menu and open the /usr/share/smash/vtk/mo-view.pvsm file.
  6. Open the anthracene-HOMO.vtk file, and you can see the contour map of HOMO.
  7. To display LUMO, open the anthracene-LUMO.vtk file after opening the /usr/share/smash/vtk/mo-view.pvsm file.

For more detailed information, please look at "[SMASH Information](https://github.com/cmsi/MateriAppsLive/wiki/SMASH)" in MateriApps LIVE! Wiki.

### <a name="xtapp"></a>xTAPP & TAPIOCA

1. Sample files are available in the following directories
    * xTAPP samples: /usr/share/xtapp/sample
    * TAPIOCA samples: /usr/share/tapioca/sample
2. Examples
    1. Make directory for execution
    
            mkdir $HOME/xtapp
    2. Copy sample shell scripts

            cp /usr/share/xtapp/check/* $HOME/xtapp
            cd $HOME/xtapp
    3. Example 1: simulation of silicon
        Execute si.sh

            sh si.sh
    5. Example 2: simulation of alpha-quarts
        Execute quartz.sh

            sh quartz.sh
    6. Execution of TAPIOCA
        Type 'tapioca' in the terminal or execute from bottom-left menu (MateriApps > tapioca).

         ![boot](GettingStarted-tapioca.jpg)

For more detailed information, "[Information of xTAPP & TAPIOCA](https://github.com/cmsi/MateriAppsLive/wiki/xTAPPTapioca)" in MateriApp LIVE! wiki.