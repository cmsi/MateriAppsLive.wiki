How to Install MateriApps Applications on Debian Bullseye/Buster/Stretch, Ubuntu Jammy/Focal/Bionic
===================================================================================================

\[English/[日本語(https://github.com/cmsi/MateriAppsLive/wiki/UsingMateriAppsInDebian)\]

1. Download the setup script ([setup.sh](https://sf.net/projects/materiappslive/files/Debian/sources/setup.sh)) and run it as a superuser.

   ```
   sudo apt -y install wget
   wget https://sf.net/projects/materiappslive/files/Debian/sources/setup.sh
   sudo sh setup.sh
   ```

1. Installation of MateriApps applications/tools

    * Abinit: `sudo apt -y install abinit`
    * AkaiKKR: `sudo apt -y install akaikkr`
    * ALAMODE: `sudo apt -y install alamode`
    * ALPS: `sudo apt -y install alps-applications alps-tutorials`
    * ALPSCore: `sudo apt -y install libalpscore-dev`
    * BSA: `sudo apt -y install bsa`
    * C-Tools: `sudo apt -y install c-tools`
    * CASINO (setup tool): `sudo apt -y install casino-setup`
    * Conquest: `sudo apt -y install conquest`
    * DCore: `sudo apt -y install triqs triqs-cthyb triqs-dfttools triqs-hubbardi dcore`
    * DDMRG: `sudo apt -y install ddmrg`
    * Feram: `sudo apt -y install feram`
    * FermiSurfer: `sudo apt -y install fermisurfer`
    * HPhi: `sudo apt -y install hphi`
    * GAMESS (setup tool): `sudo apt -y install gamess-setup`
    * Gromacs: `sudo apt -y install gromacs gromacs-data gromacs-openmpi`
    * LAMMPS: `sudo apt -y install lammps lammps-data lammps-doc liblammps`
    * mVMC: `sudo apt -y install mVMC`
    * OCTA: `sudo apt -y install octa octa-data`
    * OpenMX: `sudo apt -y install openmx openmx-data openmx-example`
    * Ovito: `sudo apt -y install ovito`
    * Quantum ESPRESSO: `sudo apt -y install quantum-espresso quantum-espresso-data`
    * RESPACK: `sudo apt -y install respack`
    * Salmon: `sudo apt -y install salmon`
    * SMASH: `sudo apt -y install smash`
    * Tapioca: `sudo apt -y install tapioca`
    * TeNeS: `sudo apt -y install tenes`
    * VESTA: `sudo apt -y install vesta`
    * VMD (setup tool): `sudo apt -y install vmd-setup`
    * Xcrysden: `sudo apt -y install xcrysden`
    * XTAPP: `sudo apt -y install xtapp xtapp-ps xtapp-util`

### FYI: What ```setup.sh``` does?

1. Put one of the following files in /etc/apt/sources.list.d/

   * [materiapps-bullseye.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-bullseye.list): MateriApps LIVE! repository for Debian 11 (bullseye)
   * [materiapps-buster.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-buster.list): MateriApps LIVE! repository for Debian 10 (buster)
   * [materiapps-stretch.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-stretch.list): MateriApps LIVE! repository for Debian 9 (stretch)
   * [materiapps-jammy.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-jammy.list): MateriApps LIVE! repository for Ubuntu 22 (jammy)
   * [materiapps-focal.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-focal.list): MateriApps LIVE! repository for Ubuntu 20 (focal)
   * [materiapps-bionic.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-bionic.list): MateriApps LIVE! repository for Ubuntu 18 (bionic)

   e.g.) for Debian 10 (buster)
   ```sh
   wget https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-buster.list
   sudo cp materiapps-buster.list /etc/apt/sources.list.d
   ```

1. Update Debian package list

   * Debian 9 (stretch), Ubuntu 16 (Xenial) or later

      ```sh
      sudo apt-get -o Acquire::AllowInsecureRepositories=true update
      ```

   * Debian 8 (jessie)

      ```sh
      sudo apt-get update
      ```

   For the moment you can safely ignore warning "No GPG Public Key".

1. Install MateriApps LIVE! GPG public key package

   * Debian 9 (stretch), Ubuntu 16 (Xenial) or later

      ```sh
      sudo apt-get -y --allow-unauthenticated install materiapps-keyring
      ```

   * Debian 8 (jessie)

      ```sh
      apt-get -y --force-yes install materiapps-keyring
      ```

1. Update Debian package list again

   ```sh
   sudo apt-get update
   ```

   There should appear no warning message this time.
