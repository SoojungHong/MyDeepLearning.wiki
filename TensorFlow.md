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

**Two parts of TensorFlow program**

A TensorFlow program is typically split into two parts: the first part builds a computation graph (this is called the construction phase), and the second part runs it (this is the execution phase). The construction phase typically builds a computation graph representing the ML model and the computations required to train it. The execution phase generally runs a loop that evaluates a training step repeatedly (for example, one step per mini-batch), gradually improving the model parameters. We will go through an example shortly.


**Autodiff (Automatic Differentiating)**

One of TensorFlow's highlight is autodiff. 

It provides several advanced optimization nodes to search for the parameters that minimize a cost function. These are very easy to use since TensorFlow automatically takes care of computing the gradients of the functions you define. This is called automatic differentiating (or autodiff).
