## Epoch vs Batch Size vs Iterations

- One Epoch is when an ENTIRE dataset is passed forward and backward through the neural network only ONCE.

- Since one epoch is too big to feed to the computer at once we divide it in several smaller batches.

- Iterations is the number of batches needed to complete one epoch.


## [Gradient Descent](https://ml-cheatsheet.readthedocs.io/en/latest/gradient_descent.html)

- It is an iterative optimization algorithm used in machine learning to find the best results (minima of a curve).

<img src="https://raw.githubusercontent.com/dearleiii/data_science_101/master/wiki_imgs/gradient_descent.png" width="600" >

To solve for the gradient, we iterate through our data points using our new m
 and b values and compute the partial derivatives. This new gradient tells us the slope of our cost function at our current position (current parameter values) and the direction we should move to update our parameters. The size of our update is controlled by the learning rate.

<img src="https://raw.githubusercontent.com/dearleiii/data_science_101/master/wiki_imgs/gradient_descent2.png" width="600" >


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


## [Activation functions](https://www.analyticsvidhya.com/blog/2017/10/fundamentals-deep-learning-activation-functions-when-to-use-them/)

Activation functions are an extremely important feature of the artificial neural networks. They basically decide whether a neuron should be activated or not. Whether the information that the neuron is receiving is relevant for the given information or should it be ignored.

`Y = Activation(sum(weight * input) + bias)`

If we do not have the activation function the weights and bias would simply do a linear transformation. A linear equation is simple to solve but is limited in its capacity to solve complex problems. A neural network without an activation function is essentially just a linear regression model. The activation function does the non-linear transformation to the input making it capable to learn and perform more complex tasks. 

Activation functions make the back-propagation possible since the gradients are supplied along with the error to update the weights and biases. Without the differentiable non linear function, this would not be possible.

- Binary Step Function: 
    
    `f(x) = 1, x>=0`

    `f '(x) = 0, for all x`

    When creating a binary classifier/ more theoretical than practical since in most cases we would be classifying the data into multiple classes than just a single class. The step function would not be able to do that.

    The gradient of the step function reduces it all to zero and improvement of the models doesn’t really happen.

- Linear Function

    The derivative of a linear function is constant i.e. it does not depend upon the input value x. This means that every time we do a back propagation, the gradient would be the same. And this is a big problem, we are not really improving the error since the gradient is pretty much the same. 

    Now if each layer has a linear transformation, no matter how many layers we have the final output is nothing but a linear transformation of the input. Hence, linear function might be ideal for simple tasks where interpretability is highly desired.


- Sigmoid

`f(x)=1/(1+e^-x)`

continuously differentiable. 

    The gradient is very high between the values of -3 and 3 but gets much flatter in other regions. How is this of any use?

    This means that in this range small changes in x would also bring about large changes in the value of Y. So the function essentially tries to push the Y values towards the extremes. This is a very desirable quality when we’re trying to classify the values to a particular class.

    Cons : As we saw previously – the function is pretty flat beyond the +3 and -3 region. This means that once the function falls in that region the gradients become very small. This means that the gradient is approaching to zero and the network is not really learning. 

- Tanh

    `tanh(x)=2sigmoid(2x)-1`

    `tanh(x)=2/(1+e^(-2x)) -1`

    - Cons: gradient vanishing potential 

- ReLU

    `f(x)=max(0,x)`

    This means that at a time only a few neurons are activated making the network sparse making it efficient and easy for computation.

    Cons: which means for activations in negative side of the graph, the gradient is zero and the weights are not updated during back propagation. This can create dead neurons which never get activated.


- Leaky ReLU

    `f(x)= ax, x<0

    = x, x>=0`