### Input format

The following file format is expected to execute the algorithm:

Each line represent a non TIS mRNA sequence, the sequence must contain 40 RNA bases (a, c, g or t).  Beside the mRNA bases the line also contains three binary flags:

1. True if the sequence has an AUG in phase.
2. True if the sequence has a stop condon in the next 100 nucleotides in the downstream region.
2. True if the sequence has the condon GAG in phase in the next 100 nucleotides in the downstream region.

Each codon is coded in a binary sequence following the table bellow:

| codon | binary representation |
|:-:|:----:|
| A | 1000 |
| C | 0100 |
| G | 0010 |
| T | 0001 |

Each binary flag is represented by the following code sequence:

| Flag Value | binary representation |
|:-:|:----:|
| True | 0001 |
| False | 0010 |

For each 64 characters in line a space must be placed, this is because those 64 binary number will be represented using an `unsigned long` with 8 bytes.  

### Dependencies

1. [Cuda 7.5](https://developer.nvidia.com/cuda-downloads)
2. MPI
3. OpenMp

### Install dependencies on OS X

* Download and install [Cuda 7.5](https://developer.nvidia.com/cuda-downloads).
    * After the installation you must define the `CUDA_HOME` environment variable, on OS X is usually locale at 
_/Developer/NVIDIA/CUDA-[CUDA-Version]_  
         `export CUDA_HOME=/Developer/NVIDIA/CUDA-7-5`
* For other dependencies the easiest way to install them is using [Homebrew](http://brew.sh/)
   1. First install homebrew using the following command:  
        `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
   2. Then, install all the required formulas:
        * `brew install open-mpi`

### Project estructure

The `bin` folder contains all script and executable used in the project. After compiling the project the following executables will be create in this folder:

1. `cuda-kmodes` The CUDA version of the k-modes algorithm, the fasted version so far.
3. `mpi-kmodes` The hybrid version of the k-modes algorithm that use MPI and OpenCV.
2. `kmodes` The sequencial version of the k-modes algorithm.

Input handle
1. `binToRNA.py` This script reads an binary code input 
 
### Compiling the code

* After the all dependencies are installed , clone the repository. This may take several minutes, the repository is large due the size of the mRNA databases.  
         `git clone git@github.com:guitcastro/CudaPredTIS.git`
* Then, just type `make` to build the project