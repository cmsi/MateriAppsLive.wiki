# Python Environment Setup in MateriApps LIVE!

\[English/[日本語](pythonenv)\]

## Overview

In the default environment of MateriApps LIVE! (recent Debian and Ubuntu), users cannot install additional packages using `pip3 install`. To install extra packages, it is necessary to build a virtual environment.

By using a virtual environment, one can safely prepare a personal Python setup without affecting the entire system. Below, we introduce two methods for creating a virtual environment:

- [venv virtual environment](#1-venv-virtual-environment)
    - Uses the Python version that is pre-installed in MateriApps LIVE!
    - Recommended if you do not need to switch Python versions

- [Miniforge virtual environment](#2-miniforge-virtual-environment)
    - Useful when you need to work with multiple different versions of Python
    - Provides flexible environment management using the `conda` command
    
---

## 1. venv Virtual Environment

### Steps

1. Create a virtual environment
   ```bash
   python3 -m venv $HOME/venv-example
   ```
   * `venv-example` can be replaced with any name of your choice.  

2. Activate the virtual environment
   ```bash
   source $HOME/venv-example/bin/activate
   ```

3. Install packages
   ```bash
   pip install package_name
   ```
   - `pip3` also works.  
   - If `requirements.txt` is available:  
     ```bash
     pip install -r requirements.txt
     ```

4. Run Python
   ```bash
   python script_name
   ```
   - `python3` also works.  

5. Deactivate the virtual environment
   ```bash
   deactivate
   ```

6. Delete the virtual environment
   ```bash
   rm -rf $HOME/venv-example
   ```

---

## 2. Miniforge Virtual Environment

### Steps

1. Install Miniforge
   ```bash
   cd $HOME
   curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
   bash Miniforge3-$(uname)-$(uname -m).sh -b
   rm -f Miniforge3-$(uname)-$(uname -m).sh
   ```

2. Activate Miniforge
   ```bash
   source $HOME/miniforge3/bin/activate
   ```

3. Create a virtual environment (example: Python 3.9)
   ```bash
   conda create -n py39 python=3.9
   ```

4. Activate the virtual environment
   ```bash
   conda activate py39
   python --version   # Verify that it shows 3.9
   ```

5. Install packages
   ```bash
   conda install package_name
   ```
   - If `requirements.txt` is available:  
     ```bash
     conda install --file requirements.txt
     ```

6. Deactivate the virtual environment
   ```bash
   conda deactivate
   ```

7. List virtual environments
   ```bash
   conda info -e
   ```

8. Delete a virtual environment (example: py39)
   ```bash
   conda env remove --name py39
   ```
