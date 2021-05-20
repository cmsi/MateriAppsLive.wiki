# Applications and Tools in MateriApps LIVE!

\[English/[日本語](ApplicationsAndTools)\]

The latest version of this document is available at https://github.com/cmsi/MateriAppsLive/wiki/ApplicationsAndTools-en

### Electronic structure calculation (solid state physics)
* ABINIT

  An open-source package for first-principles calculation based on pseudo-potential and plane-wave basis... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/97)]

* AkaiKKR

  A first-principles all-electron code package that calculates the electronic structure of condensed matters using the Green's function method (KKR)... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/147)] [[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/AkaiKKR)]

  N.B. This AkaiKKR binary package is built and distributed for trial use on MateriApps LIVE!. For extensive use or production run, please register yourself at the [AkaiKKR official web site](http://kkr.phys.sci.osaka-u.ac.jp/download.cgi) and use the recent official source code

* ALAMODE

  A program package for constructing interatomic force fields which explicitly consider lattice anharmonicity... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/155)]

* CASINO

  An open-source application for electronic structure calculation based on the diffusion Monte Carlo method... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/277)]

  N.B. MateriApps LIVE! contains a setup tool for installing CASINO automatically. Please register yourself on [CASINO download page](https://vallico.net/casinoqmc/download-casino/) and obtain a temporary download URL, or username and password, before executing the automatic installer (casino-setup)

* CIF2Cell

  A tool to generate a crystal structure part of an input file of first-principles calculation software... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/2491)]

* CONQUEST

  A linear-scaling DFT (Density Functional Theory) code based on the density matrix minimization method...   [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/402)]

* CP2K

  A program to perform atomistic and molecular simulations of solid state, liquid, molecular, and biological systems... 
  [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/421)]
 
* OpenMX

  First-principles software based on the pseudo-atomic localized basis functions... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/649)]

  N.B. various tools, such as jx, analysis_example, esp, polB, are installed under /usr/share/openmx/util

* Quantum ESPRESSO

  An open-source program for first-principles calculation based on pseudo-potential and plane-wave basis... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/740)]

* RESPACK

  RESPACK is a first-principles calculation software for evaluating the interaction parameters of materials... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/772)]

  N.B. strconv and wfn2respack tools for XTAPP are installed with the names strconv.respack and wfn2respack.respack, respectively

* SALMON

  Photo-excited electron dynamics simulator based on time-dependent density functional theory... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/326)]

* xTAPP

  A first-principles plane-wave pseudo-potential code... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/741)] [[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/xTAPPTapioca)]

### Electronic structure calculation (quantum chemistry)
* GAMESS

  An open-source application for ab initio quantum chemical calculation... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/444)] [[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/GAMESS)]
  
  N.B. MateriApps LIVE! contains a setup tool for installing GAMESS automatically. Please register yourself at [GAMESS official web site](http://www.msg.chem.iastate.edu/gamess/download.html) and obtain a password for downloading, before executing the automatic installer (gamess-setup)

* SMASH

  An open source software for massively parallel quantum chemistry calculations... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/351)]
  
### Molecular dynamics
* Gromacs

  An open-source package for molecular dynamics simulation designed for biological macromolecules... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/670)]

* LAMMPS

  A general-purpose open-source application for classical molecular dynamics simulation, distributed under the GPL license... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/613)]

* OCTA

  OCTA is an integrated simulation system for soft materials developed by the joint project of industry and academia... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/446)]

  N.B. Please read ["Software License Agreement"](https://github.com/cmsi/ma-octa/blob/master/debian/copyright) (/usr/share/doc/octa/License_jp.txt.gz) for terms of use. In addition, registration to [OCTA BBS](http://49.212.191.63/phpBB/) (free of charge) is highly recommended.

### Strongly correlated systems/effective model calculation
* ALPS

  A numerical simulation library for strongly correlated systems such as magnetic materials or correlated electrons... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/217)] [[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/ALPS)]

  N.B. Since all ALPS tools, applications, and Python modules are placed under the standard paths, there is no need to execute alpsvars.sh. Also, please use python3 instead of alpspython.

* DCore

  A tool for performing quantum many-body simulations based on dynamical mean-field theory... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/1004)]

  N.B. Postprocess tools (openmx2dcore.py and respack2wan90) are installed in /usr/share/dcore/tool.

* DDMRG

  DynamicalDMRG is a program for analyzing the dynamical properties of one-dimensional electron systems by using the density matrix renormalization group method... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/216)]

  N.B. This DDMRG binary package is built and distributed for trial use on MateriApps LIVE! For extensive use or production run, please make contact with the DDMRG developers and receive the recent source code.

* DSQSS

  DSQSS is an application program for solving quantum many body problems in a discrete set (typically a lattice)... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/180)]

* feram

  A fast molecular dynamics simulator for ferroelectrics...  [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/149)] [[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/feram)]

* HPhi

  A numerical solver package for a wide range of quantum lattice models... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/367)]

  N.B. Postprocess tools (greenr2k, etc) are installed in /usr/share/hphi/tool.

* mVMC

  A low-energy solver for quantum lattice models by using variational Monte Carlo method... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/518)]

  N.B. Execute binaries are installed as vmc and vmcdry. Pre/Postprocess tools (greenr2k, respack2wan90.py, UHF, and wout2geom.sh) are installed in /usr/share/mvmc/tool.

* TeNeS

  A solver program for two dimensional quantum lattice model based on a projected entangled pair state wavefunction... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/2291)]

* TRIQS/CTHYB

  An open-source solver for the impurity problem based on the continuous-time quantum Monte Carlo method... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/482)]

### Visualization, modeling, data analysis, supplementary tools
* Avogadro

  An open-source application of molecular modeling/editing for quantum chemical calculation... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/200)]

* BSA

  Fitting data to a scaling law of critical phenomena, we automatically estimate critical point and indices... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/174)]

* C-Tools

  A tool for producing input files of various applications for density functional theory (DFT) calculations... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/220)]

* CIF2Cell

  CIF2Cell is a tool to generate a crystal structure part of an input file of first-principles calculation software... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/2491)]

* OpenDX

  An open-source visualization tool... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/530)]

* OVITO

  An open-source application for visualization of atoms and molecules developed for molecular dynamics... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/1055)]

* ParaView

  An open-source application for analysis and visualization of two- and three-dimensional data... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/495)]

* PHYSBO

  A Python library for researchers mainly in the materials science field to perform fast and scalable Bayesian optimization... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/4996)]

* Pymol

  An application for visualization of biopolymers... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/679)]
* Rasmol

  A simple open-source application for visualization compatible to Protein Data Bank (PDB) format... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/746)]

* Tapioca

  A tool of input-file preparation and visualization for xTAPP, an application of the first-principle calculation... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/415)] [[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/xTAPPTapioca)]

* TRIQS/DFT tools

  An interface tool for combining first-principles calculation based on density functional theory  and TRIQS... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/487)]

* VESTA

  A piece of software for obtaining crystal structure and visualizing three-dimensional data that runs on Windows, Linux, and Mac OS X platforms... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/709)]

  N.B. VESTA is not a 'free' software. Please refer to [VESTA official web page](http://jp-minerals.org/vesta/jp/download.html) for more details about terms of use. The VESTA binary package included in MateriApps LIVE! is built and distributed under a permission from the authors.

* VMD

  An open-source application for modeling, visualization, and analysis of biomolecule systems such as proteins, nuclear acids, and lipid bilayers... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/728)] [[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/VMD)]
  
  N.B. MateriApps LIVE! contains a setup tool for installing VMD automatically. Please register yourself at [VMD official web site](http://www.ks.uiuc.edu/Development/Download/download.cgi?PackageName=VMD) and set your username and password before executing the automatic installer (vmd-setup).

* Wannier90

  A program for generating maximally-localized Wannier functions from results of first-principles calculation... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/689)]

* XCrySDen

  An open-source application for visualization of crystal structures and grid data that runs on most UNIX and UNIX-like platforms... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/en/app/725)]

### Operating System, Development Tools, etc

* Debian GNU/Linux basic system (including LXDE desktop)
* Editors
    * mousepad, nano, vim, emacs
* Development tools
    * gcc, g++, gfortran, python2/3, cmake, git, etc
* Libraries
    * blas, boost, eigen3, hdf5, lapack, spglib, etc
