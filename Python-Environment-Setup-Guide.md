# The Python Programming Language

[Python](https://www.python.org) is a widely used general-purpose, high-level programming language that supports multiple programming paradigms.
Its design philosophy emphasizes code readability.
Python interpreters are available for installation on many operating systems, allowing Python code execution on a wide variety of systems.

# Anaconda
For numerical or scientific programming in Python, the easiest way to get up and running is using a Python 3 distribution called the [Anaconda analytics package.](https://www.anaconda.com/) Anaconda contains a number of features which make it advantageous over a vanilla python installation.
* Anaconda installs with it's own python interpreter, so there's no need to download a separate installation of Python. 
* Anaconda contains [Numpy](http://www.numpy.org/) which provides numerical functionality to python similar to what's available in matlab. If you are already familiar with numerical programming in matlab, numpy documentation contains a [table of rough matlab-numpy equivalents](https://docs.scipy.org/doc/numpy-dev/user/numpy-for-matlab-users.html) which you will find useful 
* [Matplotlib](https://matplotlib.org/) is a feature-rich library which will allow you to automate the generation of custom plots for large datasets. [Tutorials can be found here.](https://matplotlib.org/users/tutorials.html)

## Installing Anaconda
[Download Anaconda](https://www.continuum.io/downloads) and follow the instructions on the website to install Anaconda for whatever os you're working in. I usually choose the following settings during install: 
* Install Anaconda in the default directory, so that pycharm will have an easy time finding the installation.
* Install Anaconda as the system default python
* Change the PATH variable when prompted which gives access to conda root and python from the windows command prompt. 

## Adding Packages to Anaconda 
Once anaconda is installed, you may find that you need extra libraries to extend the features available to you. These can be easily installed through conda root, which will ensure that your installation is kept updated and fully integrated. Two examples that are often used in the lab are shown below. 

### PySerial
[PySerial](http://pyserial.readthedocs.io/en/latest/pyserial.html) is a package that among other features allows your python program to communicate with an arduino program over a serial connection. Pyserial is not included with Anaconda by default. To install it, run the [following command](https://anaconda.org/anaconda/pyserial):
```
conda install -c anaconda pyserial
```
Once you've installed pyserial, you can simply call `import serial` to use it. 

### Scikit RF
[Scikit RF](http://scikit-rf.readthedocs.io/en/latest/)  is a package which contains customized plotting routines for S-Parameters, as well as functions for various microwave network operations as well as importing .Snp files. The [installation process](http://scikit-rf.readthedocs.io/en/latest/tutorials/Installation.html) is fully integrated with anacona, and uses the following command: 

Windows:
```
conda install -c conda-forge scikit-rf
```
On Mac, just open up the terminal, and use the following command: 
```
pip3 install scikit-rf
```

### Sql-Alchemy Utils

Sql-Alchemy is a package included with Anaconda by default that allows the user to access sql databases. If you want to *create* a new database, you'll need to add *sqlalchemy-utils* to your Anaconda. *sqlalchemy-utils* can be installed from the command line using the following command. 
```bash
conda install -c conda-forge  sqlalchemy-utils
```

# Pycharm
[Pycharm](https://www.jetbrains.com/pycharm/download/?gclid=Cj0KEQiA9P7FBRCtoO33_LGUtPQBEiQAU_tBgNzSrkpwgVu07YFpjQJmUMyCGt08WuXBzG6nqJrVu3UaAnzr8P8HAQ&gclsrc=aw.ds.ds&dclid=CNn-osDBx9ICFViJaQoddggFhg#section=windows) is a Python IDE that fully integrates with Github's VCS and Anaconda. Pycharm will also automatically keep your Python and Anaconda distributions up to date. Pycharm is not necessary to run this software, but it is recommended. The community edition is free and is more than sufficient for these purposes. Once you have installed Pycharm and cloned this repository from the git, make sure to select your Anaconda distribution as the project interpreter. 
### Configuring your Pycharm Installation

## Git and Github
You will want to install git to manage different versions of your code, and to have a backup. David Grayson wrote a nice introduction to Git and Github when he was TA for ECEN 452. That tutorial can be found [here.](https://github.com/HRG-Lab/Huff-Research-Group/wiki/Git) 