This page describes the first steps to get SERMeQ up and running on your computer.  Nothing too advanced, but there are slightly different procedures for Unix/Linux and Windows systems.

## Preliminaries
SERMeQ is written in the Python programming language and requires some common geoscience software packages.  Each repository branch described below has a requirements list to help you set up a working environment.

We recommend you use an integrated development environment to help you make and test tweaks to the code.  Spyder and Jupyter Lab are two good options available with the Anaconda distribution.

## On Mac / Linux
1. Install 64-bit Python 2.7 with the conda distribution.  Choose [Anaconda](https://www.anaconda.com/distribution/) if you're installing Python for the first time, and [miniconda](https://docs.conda.io/en/latest/miniconda.html) if you already have Python but don't use a package manager.
2. Clone the main branch of the repository. 
3. In the Terminal, navigate to your local clone of the repository.  There is a file there called "can_requirements.txt".
4. Create a new working environment using the command:
`conda create --name <myenv> --file can_requirements.txt`
replacing `<myenv>` with the name you wish to assign the environment.
5. Activate the environment using the command:
`source activate <myenv>`
You'll need to activate the environment each time you start a session with SERMeQ.

## On Windows
1. Install 64-bit Python and add Git Bash.  This will give you access to pip for package management. (**more detail needed here**)
2. Clone the "chadsalad" branch, which has been configured for a Windows machine.
3. Open a Git Bash window and navigate to your local clone of the repository.  There is a file there called "py2env_requirements.txt".
4. Create a new working environment from this list with pip (**implementation details**)
5. Activate the environment using the command:
`source py2env/Scripts/activate`
(**generalize**)
You'll need to activate the environment each time you start a session with SERMeQ.

 
