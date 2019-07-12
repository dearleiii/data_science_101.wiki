## Do we require [Feature Extraction in Deep Learning](http://deeplearning.stanford.edu/tutorial/supervised/FeatureExtractionUsingConvolution/)?

Deep neural networks extract feature it self using its Convolution kernels.

The biggest advantage of Deep Learning is that we do not need to manually extract features from the image. The network learns to extract features while training. You just feed the image to the network (pixel values).

What you need is to define the Neural Network architecture and a labeled dataset.
In your case you need a set of images and, for each image, you need to know if the person is crying or not.

For the NN architecure, you can choose a standard architecture such as VGG, GoogleNet or ResNet.

You should consider using a network that was trained on a large dataset (ImageNet) and finetune it to your application. This is called Transfer Learning and you can see some examples here: https://keras.io/applications/


## Types of Neural networks 

- [Deep Feedforward Networks](https://towardsdatascience.com/deep-learning-feedforward-neural-network-26a6705dbdc7)
    
    For example, for a classiﬁer, y = f*(x) maps an input x to a category y. A feedforward network deﬁnes a mapping y = f(x;θ) and learns the value of the parameters θ that result in the best function approximation.(Reference)

- Deep belief networks (Boltzmann Machine)
[Boltzmann Machine](https://skymind.ai/wiki/restricted-boltzmann-machine)

     [Unsupervised, probabilistic, generative model with entirely undirected connections between different layers](https://medium.com/datadriveninvestor/deep-learning-deep-boltzmann-machine-dbm-e3253bb95d0f). 


## Layer types

- Dense Layer / Fully connected

    Dense/fully connected layer:** A linear operation** on the layer’s input vector.

    Every input is connected to every output by a weight (so there are `n_inputs * n_outputs weights` - which can be a lot!). Generally followed by a non-linear activation function

- Convolutional

    A layer that consists of a set of “filters”. The filters take a subset of the input data at a time, but are applied across the full input (by sweeping over the input). The operations performed by this layer are still linear/matrix multiplications, but they go through an activation function at the output, which is usually a non-linear operation.

- Normalisation

    Used at the input for feature scaling, and in batch normalisation at hidden layers. Scale the input so that the output has near to a zero mean and unit standard deviation, to allow for faster and more resilient training. 


## Activation Functions 