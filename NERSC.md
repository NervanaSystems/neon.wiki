# Nervana Framework

## Description and Overview

The Nervana Framework<sup>TM</sup> is an easy to use, python-based
scalable Deep Learning library.

Deep Learning has recently achieved state-of-the-art performance in a
wide range of domains including images, speech, and text. It is seeing
adoption in the HPC community as a tool for large-scale data
processing. 

## Availability

The Nervana Framework<sup>TM</sup> is available on Edison. Any NERSC
user with access to Edison can access this library. 

<!-- List package information here -->

## How to Use 

The Nervana Framework<sup>TM</sup> consists of a python library and
the executable `neon`. A model is run by applying `neon` to a
configuration or *yaml* file that defines the model and the data source.

Several forms of *data* and *model* parallelism are supported. `neon`
is extensible and can be easily adapted to new datasets and new forms
of parallelism.

A wide range of standard Deep Learning models are supported, including
Deep Belief networks (DBN), convolutional networks (CNN), multilayer
perceptrons (MLP), autoencoders, recurrent neural nets (RNN and
LSTM). Several former state-of-the-art models are provided as examples
including the Krizhevsky convnet and the Google Brain distribute
sparse autoencoder.

### Interactive mode

Submit an interactive batch job:

    qsub -I -V -q debug -l mppwidth=24

Once you are inside the job,

    module load neon

A large list of examples are provided with the library. This is the
best way to learn how to experiment with Deep Learning using your
datasets.

    ls -al /global/project/projectdirs/nervana/neon-dev/examples/
    
    total 1152
    drwxrwxr-x 8 khosra nervana 131072 Feb  9 16:16 .
    drwxrwxr-x 9 khosra nervana 131072 Feb  9 16:16 ..
    -rwxrwxr-- 1 khosra nervana  13412 Feb  9 16:16 ANNOTATED_EXAMPLE.yaml
    drwxrwxr-x 2 khosra nervana    512 Feb  9 16:16 autoencoder
    drwxrwxr-x 2 khosra nervana    512 Feb  9 16:16 balance
    drwxrwxr-x 2 khosra nervana    512 Feb  9 16:16 convnet
    drwxrwxr-x 2 khosra nervana 131072 Feb  9 16:16 deprecated
    drwxrwxr-x 2 khosra nervana    512 Feb  9 19:45 mlp
    -rwxrwxr-- 1 khosra nervana    541 Jan 26 16:18 README.md
    drwxrwxr-x 2 khosra nervana    512 Feb  9 16:16 recurrent
    -rwxrwxr-x 1 khosra nervana    878 Feb  9 16:16 run_all_examples.sh

To run a simple multilayer perceptron (MLP) on the MNIST digit
dataset,

    % neon examples/mlp/mnist-small.yaml

The script will automatically download the model data into your
`~/data` directory and run training and classification. To run a model
parallel MLP, allocating a full processor to each node:

    % aprun -n 2 -N 2 -S 1 neon-mpi --model-par examples/mlp/mnist-small.yaml

Documentation for `neon` python classes are available via command line:

    pydoc neon.models.MLP

More extensive documentation is available on the
[web](http://framework.nervanasys.com/docs/latest/).

### Batch mode

`neon` is straightforward to run in batch mode. For example, create a
`run.pbs` file with the following contents:

    #!/bin/bash
    #PBS -l mppwidth=96
    #PBS -l walltime=00:15:00
    #PBS -q debug
    #PBS -j oe

    cd $PBS_O_WORKDIR
    aprun -n 16 -N 4 -S 2 neon-mpi --model-par examples/mlp/mnist-small.yaml

and to submit the job, you can run:

    qsub run.pbs

### Further information

Please email <nersc@nervanasys.com> to be added to our Google Groups
user help forum and get access to the online docs.








