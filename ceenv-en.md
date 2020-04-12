# ceenv (Computer Experiment Environment)

\[English/[日本語](ceenv)\]

The latest version of this document is available at https://github.com/cmsi/MateriAppsLive/wiki/ceenv-en.

* What is ceenv?

  [ceenv (Computer Experiment Environment)] (https://github.com/cmsi/MateriAppsLive/wiki/ceenv-en) is a virtual machine that works on VirtualBox. It is being developed and distributed as a training environment of UNIX (UNIX commands, network, Emacs, Gnuplot), programming language (C, C++, Fortran, Python 2/3, MPI, OpenMP, BLAS/LAPACK), etc. The whole environment is included in one VirtualBox virtual disk image, and users can use immediately by simply importing the image into VirtualBox.

 * What's [VirtualBox](https://www.virtualbox.org)?

    VirtualBox is open-source software providing a virtual machine environment. VirtualBox can be installed on Linux、macOS、Windows、Solaris. It supports most popular operating systems on x86/x64 architecture, such as FreeBSD、Linux、OpenBSD、OS/2 Warp、Windows、macOS、Solaris, etc, as guest OS. VirtualBox is distributed under GNU General Public License (GPL) Version2.

* Relation between ceenv and MateriApps LIVE!

    MateriApps LIVE! is a VirtualBox virtual machine environment based on ceenv and pre-installed with various computational materials science applications and visualization tools. By simply importing it into VirtualBox, one can immediately start various computational material science simulations, such as first-principles calculations, molecular dynamics, and effective model simulations. All the computational materials science applications included in MateriApps LIVE! have been released as Debian packages, thus one can be easily installed and run on ceenv.
