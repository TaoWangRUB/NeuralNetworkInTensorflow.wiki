Welcome to the NeuralNetworkInTensorflow wiki!
0. Purpose of the code
Neural Network is implemented using Tensorflow, deep neural network (DNN) regression algorithm is chosen to predict housing pricing of California by considering 9 features. Original code is copied from machine learning course of tersorflow https://colab.research.google.com/notebooks/mlcc/intro_to_neural_nets.ipynb?utm_source=mlcc&utm_campaign=colab-external&utm_medium=referral&utm_content=introneuralnets-colab&hl=en#scrollTo=U52Ychv9KNeH.
With similar settings I implemented the NN using the low level API, result is positive.

1. Usage of placeholder
As the name says, pleaceholder acts as a namespace that define a variable with specific type and size, but not really connects to a real data set. When define a "function" in Tensorflow, placeholder acts as a variable. For example, function f is defined as f(x, y, z) with 3 variables, where x and y are placeholders and z a predefined array or a scalar value. In the tf.session, evaluation of f can be done using the feed_dic mechanism as run(f, feed_dic{x: xdata, y: ydata}), where xdata and ydata are predefined arrays. Such placeholder and feed_dic mechanisms are intensively where are easy to parameterize the programming.

2. Dataset type in Tensorflow
During the training process, a big data chunk is usually divided into small batches each with a size of 10~100 samples. Dataset in Tensorflow provides such a method can easily conduct such division operation and the next() method return an iterator that will loop over all the batches automatically in tf.session.run() step(s). More detail could be found in the following link: https://towardsdatascience.com/how-to-use-dataset-in-tensorflow-c758ef9e4428.

3. Build the NN using the low level API of TensorFlow
Detailed implementation could be found in the script simple_neural_network.py
![Graph](https://drive.google.com/open?id=1E-fRlFURHRs96P9hB0RZ9lyS0FmcZKNP)