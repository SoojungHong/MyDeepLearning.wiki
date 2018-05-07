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

Native pip installs TensorFlow directly on your system without going through any container or virtual environment system. Since a native pip installation is not walled-off, the pip installation might interfere with or be influenced by other Python-based installations on your system. Furthermore, you might need to disable System Integrity Protection (SIP) in order to install through native pip. However, if you understand SIP, pip, and your Python environment, a native pip installation is relatively easy to perform.

Docker completely isolates the TensorFlow installation from pre-existing packages on your machine. The Docker container contains TensorFlow and all its dependencies. Note that the Docker image can be quite large (hundreds of MBs). You might choose the Docker installation if you are incorporating TensorFlow into a larger application architecture that already uses Docker.

In Anaconda, you may use conda to create a virtual environment. However, within Anaconda, we recommend installing TensorFlow with the pip install command, not with the conda install command.

NOTE: The conda package is community supported, not officially supported. That is, the TensorFlow team neither tests nor maintains the conda package. Use that package at your own risk.
Installing with Virtualenv

Take the following steps to install TensorFlow with Virtualenv:

    Start a terminal (a shell). You'll perform all subsequent steps in this shell.

    Install pip and Virtualenv by issuing the following commands:

     $ sudo easy_install pip
     $ pip install --upgrade virtualenv 

    Create a Virtualenv environment by issuing a command of one of the following formats:

     $ virtualenv --system-site-packages targetDirectory # for Python 2.7
     $ virtualenv --system-site-packages -p python3 targetDirectory # for Python 3.n
     

    where targetDirectory identifies the top of the Virtualenv tree. Our instructions assume that targetDirectory is ~/tensorflow, but you may choose any directory.

    Activate the Virtualenv environment by issuing one of the following commands:

    $ cd targetDirectory
    $ source ./bin/activate      # If using bash, sh, ksh, or zsh
    $ source ./bin/activate.csh  # If using csh or tcsh 

    The preceding source command should change your prompt to the following:

     (targetDirectory)$ 

    Ensure pip ≥8.1 is installed:

     (targetDirectory)$ easy_install -U pip

    Issue one of the following commands to install TensorFlow and all the packages that TensorFlow requires into the active Virtualenv environment:

     (targetDirectory)$ pip install --upgrade tensorflow      # for Python 2.7
     (targetDirectory)$ pip3 install --upgrade tensorflow     # for Python 3.n


    Optional. If Step 6 failed (typically because you invoked a pip version lower than 8.1), install TensorFlow in the active Virtualenv environment by issuing a command of the following format:

     $ pip install --upgrade tfBinaryURL   # Python 2.7
     $ pip3 install --upgrade tfBinaryURL  # Python 3.n 

    where tfBinaryURL identifies the URL of the TensorFlow Python package. The appropriate value of tfBinaryURL depends on the operating system and Python version. Find the appropriate value for tfBinaryURL for your system here. For example, if you are installing TensorFlow for macOS, Python 2.7, the command to install TensorFlow in the active Virtualenv is as follows:

     $ pip3 install --upgrade \
     https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-1.8.0-py3-none-any.whl

If you encounter installation problems, see Common Installation Problems.
Next Steps

After installing TensorFlow, validate your installation to confirm that the installation worked properly.

Note that you must activate the Virtualenv environment each time you use TensorFlow in a new shell. If the Virtualenv environment is not currently active (that is, the prompt is not (<i>targetDirectory</i>), invoke one of the following commands:

$ cd targetDirectory
$ source ./bin/activate      # If using bash, sh, ksh, or zsh
$ source ./bin/activate.csh  # If using csh or tcsh 

Your prompt will transform to the following to indicate that your tensorflow environment is active:

 (targetDirectory)$ 

When the Virtualenv environment is active, you may run TensorFlow programs from this shell.

When you are done using TensorFlow, you may deactivate the environment by issuing the following command:

 (targetDirectory)$ deactivate 

The prompt will revert back to your default prompt (as defined by PS1).
Uninstalling TensorFlow

If you want to uninstall TensorFlow, simply remove the tree you created. For example:

 $ rm -r ~/tensorflow 

Installing with native pip

We have uploaded the TensorFlow binaries to PyPI. Therefore, you can install TensorFlow through pip.

The REQUIRED_PACKAGES section of setup.py lists the packages that pip will install or upgrade.
Prerequisite: Python

In order to install TensorFlow, your system must contain one of the following Python versions:

    Python 2.7
    Python 3.3+

If your system does not already have one of the preceding Python versions, install it now.

When installing Python, you might need to disable System Integrity Protection (SIP) to permit any entity other than Mac App Store to install software.
Prerequisite: pip

Pip installs and manages software packages written in Python. If you intend to install with native pip, then one of the following flavors of pip must be installed on your system:

    pip, for Python 2.7
    pip3, for Python 3.n.

pip or pip3 was probably installed on your system when you installed Python. To determine whether pip or pip3 is actually installed on your system, issue one of the following commands:

$ pip -V  # for Python 2.7
$ pip3 -V # for Python 3.n 

We strongly recommend pip or pip3 version 8.1 or higher in order to install TensorFlow. If pip or pip3 8.1 or later is not installed, issue the following commands to install or upgrade:

$ sudo easy_install --upgrade pip
$ sudo easy_install --upgrade six 

Install TensorFlow

Assuming the prerequisite software is installed on your Mac, take the following steps:

    Install TensorFlow by invoking one of the following commands:

     $ pip install tensorflow      # Python 2.7; CPU support
     $ pip3 install tensorflow     # Python 3.n; CPU support


    If the preceding command runs to completion, you should now
     validate your installation.

    (Optional.) If Step 1 failed, install the latest version of TensorFlow by issuing a command of the following format:

     $ sudo pip  install --upgrade tfBinaryURL   # Python 2.7
     $ sudo pip3 install --upgrade tfBinaryURL   # Python 3.n 

    where tfBinaryURL identifies the URL of the TensorFlow Python package. The appropriate value of tfBinaryURL depends on the operating system and Python version. Find the appropriate value for tfBinaryURL here. For example, if you are installing TensorFlow for macOS and Python 2.7 issue the following command:

     $ sudo pip3 install --upgrade \
     https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-1.8.0-py3-none-any.whl 

    If the preceding command fails, see installation problems.

Next Steps

After installing TensorFlow, validate your installation to confirm that the installation worked properly.
Uninstalling TensorFlow

To uninstall TensorFlow, issue one of following commands:

$ pip uninstall tensorflow
$ pip3 uninstall tensorflow 

Installing with Docker

Follow these steps to install TensorFlow through Docker.

    Install Docker on your machine as described in the Docker documentation.

    Launch a Docker container that contains one of the TensorFlow binary images.

The remainder of this section explains how to launch a Docker container.

To launch a Docker container that holds the TensorFlow binary image, enter a command of the following format:

 $ docker run -it -p hostPort:containerPort TensorFlowImage 

where:

    -p hostPort:containerPort is optional. If you'd like to run TensorFlow programs from the shell, omit this option. If you'd like to run TensorFlow programs from Jupyter notebook, set both hostPort and containerPort to 8888. If you'd like to run TensorBoard inside the container, add a second -p flag, setting both hostPort and containerPort to 6006.
    TensorFlowImage is required. It identifies the Docker container. You must specify one of the following values:
        tensorflow/tensorflow: TensorFlow binary image.
        tensorflow/tensorflow:latest-devel: TensorFlow Binary image plus source code.

The TensorFlow images are available at dockerhub.

For example, the following command launches a TensorFlow CPU binary image in a Docker container from which you can run TensorFlow programs in a shell:

$ docker run -it tensorflow/tensorflow bash

The following command also launches a TensorFlow CPU binary image in a Docker container. However, in this Docker container, you can run TensorFlow programs in a Jupyter notebook:

$ docker run -it -p 8888:8888 tensorflow/tensorflow

Docker will download the TensorFlow binary image the first time you launch it.
Next Steps

You should now validate your installation.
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