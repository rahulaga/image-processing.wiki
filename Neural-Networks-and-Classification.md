Trying to classify handwritten digits 0-9 is apparently a classic problem and certainly easy to understand what we are trying to accomplish. Excellent high level description about Neural Networks and also the very detailed math by [Michael Neilsen](http://neuralnetworksanddeeplearning.com/chap1.html) is available. However keeping to a more practical applications approach:
* Our goal is to identify the digits 0-9 given an image of a digit
* [MNIST](http://yann.lecun.com/exdb/mnist/) is a database of 70k such images that are already correctly classified so that we can train, validate and test our network
* Images are grayscale with 0.0 representing white and 1.0 black and the range in between for each pixel
* Each pixel forms the input and there are 10 possible outputs, one for each digit
* Each image is 28x28 so 784 input layer neurons



