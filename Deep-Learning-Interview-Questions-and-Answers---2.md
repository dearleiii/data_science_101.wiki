## [Batch normalization ](https://towardsdatascience.com/batch-normalization-in-neural-networks-1ac91516821c)

- Input Layer: 

    We normalize the input layer by adjusting and scaling the activations. For example, when we have features from 0 to 1 and some from 1 to 1000, we should normalize them to speed up learning. 


- Hidden Layer: 

   Pros: Improve training efficiency 

   Make weights deeper in the network more robust to train 

   [2nd reason why it works](https://www.youtube.com/watch?v=nUUqwaxLnWs)

   Covariance shift: if the distribution of the input set changes might need to retrain the function. 

   In training, the previous layers can be understood as the distribution of inputs sets changes. Batch norm ensures that the mean and variance of previous layers at least stays the same. (~ mean= 0/ variance = 1)
   
   The training can be bit more independent of the previous layer. 

<img src="https://raw.githubusercontent.com/dearleiii/data_science_101/master/wiki_imgs/batchnorm.png" width="500" >

   Theory: 

   To increase the stability of a neural network, batch normalization normalizes the output of a previous activation layer by subtracting the batch mean and dividing by the batch standard deviation.


## Differentiability and continuity

<img src="https://raw.githubusercontent.com/dearleiii/data_science_101/master/wiki_imgs/differentiable.png" width="500" >


## Handling overfitting in deep learning models

- The best option is to get more training data

- Reduce the network’s capacity by removing layers or reducing the number of elements in the hidden layers

- Apply regularization, which comes down to adding a cost to the loss function for large weights

- Use Dropout layers, which will randomly remove certain features by setting them to zero
    
    Set output features of a layer to zero.


## Vanish gradient 

## Types of Optimizers


