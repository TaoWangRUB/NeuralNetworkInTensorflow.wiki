Welcome to the NeuralNetworkInTensorflow wiki!
1. Usage of placeholder
As the name says, pleaceholder acts as a namespace that define a variable with specific type and size, but not really connects to a real data set. When define a "function" in Tensorflow, placeholder acts as a variable. For example, function f is defined as f(x, y, z) with 3 variables, where x and y are placeholders and z a predefined array or a scalar value. In the tf.session, evaluation of f can be done using the feed_dic mechanism as run(f, feed_dic{x: xdata, y: ydata}), where xdata and ydata are predefined arrays. Such placeholder and feed_dic mechanisms are intensively where are easy to parameterize the programming.

2. Dataset type in Tensorflow
During the training process