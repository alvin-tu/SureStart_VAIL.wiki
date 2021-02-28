## 2/8/2021

I hope to learn more about Python, and more specifically using Python for machine learning and AI.
I recently learned how to use the Tensorflow model with Javascript for image-based predictions.
Although I am very busy with college work, I am passionate about expanding my knowledge in Python. 

## 2/9/2021

I was actually unable to complete this task on the day of. I had trouble with my Jupyter Notebook directory having space in my username. I eventually solved this problem by using a different laptop, although it is troublesome. I learned how to use Jupyter Notebook through conda, and also the types of machine learning. In this case, there are supervised and unsupervised machine learning. For supervised, we are given input and output variables, and we determine the correctness of the mapping of the input and output. For unsupervised machine learning, we are only given inputs and the algorithm is supposed to form relationships and patterns within the data itself. In addition, I learned how machine learning attempts to minimize errors. There are two machine learning systems, regression and classification. Regression deals with a continuous spectrum, while classification deals with true/false type predictions. 

After, I did an activity using Jupyter Notebook and scikit to better understand how machine learning is applied. Scikit provides a large library of supervised and unsupervised learning, and it is also the cleanest. I worked on implementing a decision tree to be visualized using graphviz. Scikit cannot visualize without graphviz, Pandas, or other data-analysis libraries because Scikit is only concerned with data modeling, not with the loading, handling, manipulating, and visualising of data.

## 2/10/2021

Because I was behind on Day 2, I am catching up on this day a little later. In the past, I have used Tensorflow in a Hackathon to do an image prediction web app! However, that was only an application of Tensorflow. Today, I learned about what, how, and why Tensorflow works. In a general sense, Tensors are mathematical representations of physical entities that can be characterized by magnitude and MULTIPLE directions, similar to a vector. The Tensorflow library allows us to do numerical computations through data flow graphs. In these graphs, the nodes represent mathematical operations, while the edges represent data. A tensor can be represented by an array of 3R numbers in a 3-dimensional space. Here, "R" means the rank of the tensor, meaning we can go up to multiple dimensions. Tensors are useful for processing complex data because we can simplify them down to understandable mathematical operations. In this way, we can process images to data which a computer can read, and then do something with that data! This would be the case in image detection programs. From the computations ran online, I noticed that indeed, tensors output complex images into data such as numbers. 

## 2/11/2021

Today, I learned about deep learning and neural networks. Deep learning implicitly comes up with important conclusions based on input data by unsupervised or semisupervised learning. The machine learns from representative examples rather than task-specific algorithms. There are a few differences between deep learning and machine learning. DL requires large amounts of data, while ML can get away from smaller datasets granted they are high quality. DL is computation-heavy, something ML isn't always. DL draws accurate conclusions from raw data, while ML carefully pre-processes data. In addition, DL has the advantage of identifying patterns and anomalies in large volumes of raw data and does not rely on human expertise. Unfortunately, again, DL requires LARGE amounts of data, cannot provide reasons for its conclusions and is very costly to use. When it is used, DL can be used for speech and pattern recognition, natural language processing, and more. 

To understand how DL works, one must understand neurons and neural networks. A neural network can comprise of neurons, synapses and weights, and a bias. There are different neural networks for different applications, but Convolutional neural networks are the bread and butter of today. It is the most used and is designed by image convolution. 

A problem I wanted to originally solve for my hackathon was a translater for sign language. Therefore, I found a dataset for sign language here: [https://github.com/HealthHackAu2018/auslan-alphabet-images](https://github.com/HealthHackAu2018/auslan-alphabet-images). For this problem, we can apply a YOLO algorithm for object detection to identify the sign language, and use that data in congruence with our dataset to translate. 

## 2/16/2021

Today, I learned about biases. In general, there are many types of biases, and I have learned about them in previous stats/psychology courses. However, today I learned how those biases affect Machine Learning. In fact, it is a human bias that could lead to errors in machine learning algorithms. For example, we had a simple riddle about a doctor, a father, and a son. In the riddle, most people did not consider that the doctor could be the mother. This is a simple yet powerful riddle that demonstrated how human bias affects results. In particular, the way a human thinks can ultimately skew data, resulting in a bias in AI. However, it is important to make clear that bias is not always a bad thing. 

To visualize this, we played a game. In the game, I had to "hire" people based on their skills. As someone who is personally trying to get hired, I valued ambition and skills more than anything. Unbeknownst to myself, I was actually biased in picking candidates. I actually picked more orange candidates than blue ones. In the end, the game proceeds to use AI to pick candidates to hire. Some concepts utilized are prediction algorithms based on large datasets. In this case, a Google dataset was used along with my hiring patterns to make predictions on what a "good" candidate to hire is. 

In the real world, a good example of biased machine learning models is facial recognition for a specific trait. The specific trait could be, as presented in the slides, homosexuality. When looking for these types of traits, it is VERY subjective what a homosexual person would look like (and also offensive...), so the machine learning model would be biased from what a human would think.   

## 2/17/2021

Today, I went into more detail on CNN Architecture. I about fully connected layers in convolutional neural networks. A CNN is different from a fully connected neural network as the classic architecture of neural networks is inefficient in computer vision. Image inputs would require WAY too many connections. On the other hand, CNN's recognize that an image is composed of smaller elements that can be parsed for specific outputs. What I mean by this is that they can take inputs into a pooling/convolution mechanism to output single vectors of values, each representing a probability that a certain feature could belong to (belong to in this case means belonging to a label i.e. fur may be labeled to mammal). In this way, CNN's specialize in image classification. 

Fully connected layers take the end result of the convolution/pooling process and reaches an image classification decision. There are several types of layers:

* Convolutional Layer: a filter that passes over the image, scanning a few pixels at a time and predicting the label mentioned previously.

* Pooling Layer: Simplifies information from convolutional layer while maintaining most important info 

* Full connected input layer: Takes output and "flattens" them into a single vector that will be used for input in the next step

* First fully connected layer: takes the inputs and applies a weight to predict

* Fully connected output layer: gives a probability for each label

These layers work together to process an image into simplified information, which is then used as an input where a weight is applied to it for a prediction. After, the final labels have their probabilities (basically how high of a chance the prediction is correct) processed. 

## 2/23/21

Today, I learned how to choose an activation function for deep learning. There are different activation functions. For example, there are linear, exponential, rectified linear and variations, logistic, and hyperbolic tangent. Activation functions are a key part of neural network designs. They define how the weighted sum of the input is transformed into an output from a node or nodes in a layer of the network. A network can contain three layers: an input, hidden, and output layer. Hidden layers receive input from another layer. The output layer is the layer in a neural network model that directly outputs a prediction.

The advantage of using ReLu activation is that it avoids and rectifies vanishing gradient problems. In addition, it is much simpler computational-wise versus the other activation functions. 