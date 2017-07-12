# Using PARIS on HZDR Cluster

This short tutorial is intended to enable the user to run the PARIS program on GPU hardware installed at the GPU hotel of the HZDR HPC cluster. Before starting the user is required to familiarize himself with general cluster usage:

[HPC Cluster Usage Tutorial](https://www.hzdr.de/db/Cms?pOid=47864&pNid=3529&pLang=en)

## First steps

Log on the cluster using

    ssh -X hypnos

to get a shell on one of the headnodes. The optional parameter -X enables graphical output.

Load the required software packages to compile and run the PARIS program using

    module load gcc/5.3.0
    module load cuda/8.0.61
    module load boost
    module load git
    module load cmake/3.7.2


The user might load these software packages automatically during cluster log on by modifying the respective lines in the `own.modules` file which is located in the user's home directory.

To monitor the status of jobs and nodes use the two GUI programs `xpbs` and `xpbsmon` as instructed in the HPC Cluster Usage Tutorial. The GPU hotel node is named `gpu006`.

## Accessing the GPU hotel node

### Interactive job submission

For compilation of the PARIS program and for interactive program testing and interaction, an interactive shell has to be acquired in the queue “gpu-hotel” by submission of an interactive job using the option –I of the qsub command

    qsub -q gpu-hotel -I -l nodes=1:ppn=3 -X -l walltime=4:00:00

with the parameters

- `-q` queue-name (here: gpu-hotel)
- `-I` (upper case i) for interactive
- `-l nodes=X:ppn=Y` with X being the number of compute nodes and Y being the number of processor cores per node (at gpu-hotel ppn=3 per requested GPU as per general consent)
- `-X` for graphical interface
- `-l walltime=hh:mm:ss` job runtime (at gpu-hotel: default 4:00:00 and max. 24:00:00 as per general consent)

The interactive job will be granted within 25 seconds if available, otherwise the qsub command will wait indefinitely.

### Retrieval and compilation of PARIS program

Clone the PARIS program to a local path using git

    git clone https://github.com/HZDR-FWDF/PARIS.git /path/to/your/local/paris/folder

and compile the program as described in the [PARIS Build instructions](https://github.com/HZDR-FWDF/PARIS/wiki/Build-instructions)
while being logged on the gpu hotel hardware node.

### Masking your own GPU hardware and running PARIS

The gpu hotel hardware environment might be explored using

    user@gpu006>nvidia-smi

to retrieve the PCI-bus-ID of the respective GPU hardware.

As per tactic consent, the user should only use his own GPU hardware provided to gpu-hotel. A quick and easy solution is to use the environment variable `CUDA_VISIBLE_DEVICES` to restrict the devices that the PARIS program sees. Since by default the CUDA-API enumerates and sorts devices by their compute capabilities and, however, `nvidia-smi` only provides PCI-bus-ID enumeration, the environment variable `CUDA_DEVICE_ORDER` has to be used to change the CUDA-API enumeration behavior:

    user@gpu006>export CUDA_DEVICE_ORDER=PCI_BUS_ID
    user@gpu006>export CUDA_VISIBLE_DEVICES=X

thereby X has to be replaced by the GPU PCI bus ID.

Then the PARIS program can be run from the command line

    user@gpu006>./paris [...]

using the appropriate command line parameters ([Usage](https://github.com/HZDR-FWDF/PARIS/wiki/Usage)).

Access to the HPC data storage is available through the paths `/net/cns`, `/data` and `/bigdata`.

## Batch processing

To be done…



[Home](https://github.com/HZDR-FWDF/PARIS/wiki/Home/)