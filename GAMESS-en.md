\[English/[日本語](GAMESS)\]

# How to install GAMESS using GAMESS Setup

  1. Obtain a download password from https://www.msg.chem.iastate.edu/gamess/License_Agreement.html (with choosing ""GAMESS ... for 64bit x86_64..." in "Source Code Distribution" section). Note that the password changes every week, and you have to obtain a new password again after expiration
  1. Start MateriApps LIVE!
  1. Start "GAMESS Setup" from "MateriApps" menu (or you can start "gamess-setup" from terminal)
  1. Input username (```source```) and download password, and click "Install" bottun
  1. Wait until the installation finishes for 5 to 10 minutes (progress will be displayed in log window)
  1. Script ```rungs``` and sample input files are installed under ```$HOME/bin``` and ```$HOME/share/gamess/tests```, respectively

# A simple example of running GAMESS

  1. Make scratch directory

     ```sh
     mkdir $HOME/scr
     ```

  1. Remove outputs from previous run

     ```sh
     rm $HOME/scr/exam01.*
     ```

  1. Prepare input files and execute GAMESS (using single process)

     ```sh
     mkdir gamess
     cd gamess
     cp $HOME/share/gamess/tests/standard/exam01.inp .
     rungms exam01.inp 00 1
     ```