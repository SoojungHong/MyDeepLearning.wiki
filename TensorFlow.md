**What is TensorFlow?** 

TensorFlow is a powerful open source software library for numerical computation, particularly well suited and fine-tuned for large-scale Machine Learning. Its basic principle is simple: you first define in Python a graph of computations to perform and then TensorFlow takes that graph and runs it efficiently using optimized C++ code.
The following is an example pf the graph of computation. 

![](https://www.safaribooksonline.com/library/view/hands-on-machine-learning/9781491962282/assets/mlst_0901.png)



**Advantage to use TensowFlow**

it is possible to break up the graph into several chunks and run them in parallel across multiple CPUs or GPUs. TensorFlow also supports distributed computing, so you can train colossal neural networks on humongous training sets in a reasonable amount of time by splitting the computations across hundreds of servers 

TensorFlow can train a network with millions of parameters on a training set composed of billions of instances with millions of features each.


**Python API**

It provides a very simple Python API called TF.Learn2 (tensorflow.contrib.learn), compatible with Scikit-Learn. As you will see, you can use it to train various types of neural networks in just a few lines of code. It was previously an independent project called Scikit Flow. 


Several other high-level APIs have been built independently on top of TensorFlow, such as Keras (now available in tensorflow.contrib.keras) or Pretty Tensor.


**How to distribute TensorFlow across multiple devices**
![](https://www.safaribooksonline.com/library/view/hands-on-machine-learning/9781491962282/assets/mlst_1201.png)


**How to install TensorFlow in Anaconda environment**

(reference : https://www.tensorflow.org/install/install_mac)


Installing TensorFlow on macOS

This guide explains how to install TensorFlow on macOS. Although these instructions might also work on other macOS variants, we have only tested (and we only support) these instructions on machines meeting the following requirements:

    macOS 10.12.6 (Sierra) or higher

Note: There are known, accuracy-affecting numerical issues before macOS 10.12.6 (Sierra) that are described in GitHub#15933.
Note: As of version 1.2, TensorFlow no longer provides GPU support on macOS.
Determine how to install TensorFlow

You must pick the mechanism by which you install TensorFlow. The supported choices are as follows:

    Virtualenv
    "native" pip
    Docker
    installing from sources, which is documented in a separate guide.

We recommend the Virtualenv installation. Virtualenv is a virtual Python environment isolated from other Python development, incapable of interfering with or being affected by other Python programs on the same machine. During the Virtualenv installation process, you will install not only TensorFlow but also all the packages that TensorFlow requires. (This is actually pretty easy.) To start working with TensorFlow, you simply need to "activate" the virtual environment. All in all, Virtualenv provides a safe and reliable mechanism for installing and running TensorFlow.

In Anaconda, you may use conda to create a virtual environment. However, within Anaconda, we recommend installing TensorFlow with the pip install command, not with the conda install command.

NOTE: The conda package is community supported, not officially supported. That is, the TensorFlow team neither tests nor maintains the conda package. Use that package at your own risk.
Installing with Anaconda

The Anaconda installation is community supported, not officially supported.

Take the following steps to install TensorFlow in an Anaconda environment:

    Follow the instructions on the Anaconda download site to download and install Anaconda.

    Create a conda environment named tensorflow by invoking the following command:

    $ conda create -n tensorflow pip python=2.7 # or python=3.3, etc.

    Activate the conda environment by issuing the following command:

    $ source activate tensorflow
     (targetDirectory)$  # Your prompt should change

    Issue a command of the following format to install TensorFlow inside your conda environment:

    (targetDirectory)$ pip install --ignore-installed --upgrade TF_PYTHON_URL

    where TF_PYTHON_URL is the URL of the TensorFlow Python package. For example, the following command installs the CPU-only version of TensorFlow for Python 2.7:

     (targetDirectory)$ pip install --ignore-installed --upgrade \
     https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-1.8.0-py2-none-any.whl


**Be careful when you import TensorFlow in Anaconda**
How to fix error
https://stackoverflow.com/questions/44619596/tensorflow-import-error-in-anaconda