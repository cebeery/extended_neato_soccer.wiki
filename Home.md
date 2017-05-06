# CompRobo Final Project: Neato Soccer, Extended Edition
For this project, our ostensible goal is to program a robot (a neato vacuum cleaner) to recognize a soccer ball visually, approach it, and kick it. The real purpose is to develop our own learning goals around object recognition via a neural network and computer vision. The project is largely split along those lines.

## Project Goals
To see a description of the originally proposed project, goals, and timeline see the [Project Proposal](https://github.com/cebeery/extended_neato_soccer/wiki/Project-Proposal) and [Proposed Timeline](https://github.com/cebeery/extended_neato_soccer/wiki/Proposed-Timeline) pages.

## The Story So Far
As a part of documenting our learning during the development project, a few incremental blog posts about the paths we took as we developed the computer vision and neural network parts of the software were made. These story blurbs can be navigated to from the right-hand side page menu. Like the the project, these blurbs are divided into [Neural Network](https://github.com/cebeery/extended_neato_soccer/wiki/Story-Blurbs:-Neural-Network), [Vision Suite](https://github.com/cebeery/extended_neato_soccer/wiki/Story-Blurbs:-Vision-Suite), and [Framework](https://github.com/cebeery/extended_neato_soccer/wiki/Story-Blurbs:-Framework) groupings.  

## Final Project Implementation Overview

> Framework

### Neural Network
This was our first time working with neural networks or machine learning in general. Because we were so new, we took special care to make a tool-set that was readily reconfigurable as we experimented and had an unchanging and simple interface for client code. The specific modules we created were:

- data gathering: `[balltinder.py](https://github.com/cebeery/extended_neato_soccer/blob/master/scripts/NeuralNet/balltinder.py)`
- network configuration and training: `[neuralnet.py](https://github.com/cebeery/extended_neato_soccer/blob/master/scripts/NeuralNet/neuralnet.py)`
- client-code interface: `[balldetector.py](https://github.com/cebeery/extended_neato_soccer/blob/master/scripts/NeuralNet/balldetector.py)`
- network testing: `[predictnode.py](https://github.com/cebeery/extended_neato_soccer/blob/master/scripts/NeuralNet/predictnode.py)`

To support these, we also created:

- general utilities for file and image handling: `[utils.py](https://github.com/cebeery/extended_neato_soccer/blob/master/scripts/NeuralNet/utils.py)`
- configuring settings across all modules: `[config.py](https://github.com/cebeery/extended_neato_soccer/blob/master/scripts/NeuralNet/config.py` & `[config.ini](https://github.com/cebeery/extended_neato_soccer/blob/master/scripts/NeuralNet/config.ini`

In this report section, we'll step briefly through each core module, describing its role in our code, and details of note. We end the section with a brief description of our results.

#### Data Gathering with Ball Tinder
One of the first challenges we faced was the need to quickly gather and tag a series of images of the soccer ball. To do this, we created a program named 'Ball Tinder'. When run, Ball Tinder streams frames from the neato's camera, crops the image to a square and down-samples it, and accepts user input to classify the frames as either a ball or not a ball. For a control scheme, we chose to use the arrow keys to classify incoming frames, taking inspiration from the popular app Tinder (thus the name).

Ball Tinder was a great asset to our project as it made data gathering, formatting, and classification a short exercise. With it, we gathered, formatted, and classified over 1000 images total in less than a couple hours.

#### Neural Net Configuration and Training
We entered highly unsure of what appropriate configurations of a neural network might be. Largely following [Daniel Nouri's excellent tutorial](http://danielnouri.org/notes/2014/12/17/using-convolutional-neural-nets-to-detect-facial-keypoints-tutorial/), we opted to use the library [NoLearn](https://pypi.python.org/pypi/nolearn), which wraps [Lasagne](https://pypi.python.org/pypi/Lasagne), which wraps [Theano](https://pypi.python.org/pypi/Theano).

Ultimately, to test different network concepts, we created a `Network` class that has access to a constant dictionary of available network configurations including multi-layered perceptrons (MLP) with varying numbers of hidden nodes and convolutional networks (conv nets). Based on the network type specified in the `config.ini` file, the network configuration and training script will automatically configure the network, load in images, train, and save the network to a file storage. To allow us to iterate quickly, the script is able to make all of the necessary configuration and filepath changes without having the code touched; it relies only on the config file. To save space, the training images are not included with our code, but rather, the trained network weights are uploaded as the useful data that feed our various network configurations.

#### Client-Code Interface to Network
To create a simple client interface to our network that could be used outside of the Neural Net collection of modules, we created `balldetector.py`. By loading a saved, trained network using our neural net training script, and using it to classify an image sent from the client code, we are able to return a simple True/False prediction of whether or not the image contains a ball. Similar to the training code, all of the information pertaining to which network to load, and any specialized parameters are handled by the configuration file, `config.ini`. Effectively, this meant that the only file a client would potentially touch would be the config. Avoiding code-edits when training several types of networks saved us a great deal of debugging time and allowed us to rapidly iterate on network configurations and test data.


#### Results
Ultimately, our neural network was able to detect our target soccer ball most anywhere in an image at a distance of about two feet or less. We found our greatest success with a 5-layer multi-layered perceptron (MLP) with 100 neurons in each of the layers, trained on images down-sampled to a standard 64x64 RGB format. Based on our testing, we believe that his network effectively learned to detect the soccer ball based on its fairly unique green color. A convolutional network using grayscale images may have had the potential to create a more robust, pattern-detecting network, but we ran into difficulties when training that network because our laptops were unable to train it to convergence before running out of available memory and locking up.

If we were to fine-tune the network configurations, collect additional training data, and train the network on a more powerful computer, we are confident that we could scale up the accuracy and detection range of our network with no more than a few code-edits and a fair amount of experimentation.


> Vision Suite Implementations
>> AccuracyChecker
