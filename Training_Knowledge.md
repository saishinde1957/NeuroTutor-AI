# NeuroTutor AI – Training Knowledge

## 1. Artificial Intelligence Fundamentals

Artificial Intelligence is the field of creating systems capable of performing tasks that normally require human intelligence.

Machine Learning is a subset of AI in which systems learn patterns from data.

Deep Learning is a subset of Machine Learning that uses neural networks with multiple layers.

## 2. Artificial Neurons

An artificial neuron receives inputs, multiplies them by weights, adds a bias, and passes the result through an activation function.

The weighted sum is:

\[
z = \sum_{i=1}^{n} w_i x_i + b
\]

The output is:

\[
a = f(z)
\]

Where:

- \(x_i\): Input values.
- \(w_i\): Weights.
- \(b\): Bias.
- \(z\): Weighted sum.
- \(f\): Activation function.
- \(a\): Neuron output.

## 3. Activation Functions

Activation functions introduce non-linearity into neural networks.

### Sigmoid

\[
\sigma(z)=\frac{1}{1+e^{-z}}
\]

Its output ranges between 0 and 1.

### ReLU

\[
ReLU(z)=\max(0,z)
\]

Negative values become zero, while positive values remain unchanged.

### Tanh

\[
\tanh(z)=\frac{e^z-e^{-z}}{e^z+e^{-z}}
\]

Its output ranges between -1 and 1.

## 4. Loss Functions

A loss function measures the difference between a model's prediction and the actual target.

### Mean Squared Error

\[
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2
\]

Where:

- \(y_i\): Actual value.
- \(\hat y_i\): Predicted value.
- \(n\): Number of observations.

For a single prediction, a common squared-error expression is:

\[
L=\frac{1}{2}(y-\hat y)^2
\]

The factor \(1/2\) simplifies differentiation.

## 5. Gradient Descent

Gradient descent is an optimisation method used to minimise a model's loss.

The weight update rule is:

\[
w_{\text{new}}=w_{\text{old}}-\eta\frac{\partial L}{\partial w}
\]

The bias update rule is:

\[
b_{\text{new}}=b_{\text{old}}-\eta\frac{\partial L}{\partial b}
\]

Where \(\eta\) represents the learning rate.

The gradient indicates the direction of the steepest increase in loss. Therefore, gradient descent moves in the negative gradient direction.

## 6. Forward Propagation

Forward propagation is the process of passing input data through the network to calculate a prediction.

General steps:

1. Receive input values.
2. Multiply inputs by their corresponding weights.
3. Add the bias.
4. Apply the activation function.
5. Pass the output to the next layer.
6. Calculate the final prediction.
7. Compare the prediction with the target using a loss function.

## 7. Backpropagation

Backpropagation calculates how much each weight and bias contributes to the prediction error.

It uses the chain rule of calculus to calculate gradients from the output layer towards earlier layers.

For a single output neuron with sigmoid activation and squared-error loss:

\[
\delta_{\text{output}}=(\hat y-y)\hat y(1-\hat y)
\]

For a weight connected to an input:

\[
\frac{\partial L}{\partial w_i}=\delta_{\text{output}}x_i
\]

For the bias:

\[
\frac{\partial L}{\partial b}=\delta_{\text{output}}
\]

For hidden layers, the error is propagated backwards using the weights connecting the layers and the derivative of the activation function.

## 8. Multiple Hidden Layers

A neural network can contain multiple hidden layers.

Each layer receives the previous layer's activations and produces new activations.

For layer \(l\):

\[
z^{(l)}=W^{(l)}a^{(l-1)}+b^{(l)}
\]

\[
a^{(l)}=f(z^{(l)})
\]

The output layer calculates the prediction. Backpropagation then calculates gradients for each layer in reverse order.

For a hidden layer:

\[
\delta^{(l)}=
\left((W^{(l+1)})^T\delta^{(l+1)}\right)
\odot f'(z^{(l)})
\]

Here, \(\odot\) means element-wise multiplication.

## 9. Neural Network Training

Important training terms:

- **Epoch:** One complete pass through the training dataset.
- **Iteration:** One parameter-update step during training.
- **Batch:** A group of training examples processed together.
- **Learning rate:** Controls the size of parameter updates.
- **Overfitting:** When a model performs well on training data but poorly on unseen data.
- **Underfitting:** When a model fails to learn the underlying patterns adequately.

## 10. Python Implementation

Students should understand how mathematical operations translate into code.

Useful Python libraries include:

- NumPy: Numerical calculations and arrays.
- Pandas: Data handling.
- Matplotlib: Data visualisation.
- Scikit-learn: Data preparation and traditional machine learning.
- PyTorch and TensorFlow: Deep Learning frameworks.

The agent should also be able to explain basic neural network implementations from scratch using Python.

## 11. Advanced Learning Topics

Introduce advanced topics progressively:

- Convolutional Neural Networks and image processing.
- Recurrent Neural Networks and sequential data.
- Transformers and attention mechanisms.
- Tokenisation and embeddings.
- Large Language Models.
- Deep Learning applications.

## 12. Important Teaching Rule

The agent must distinguish between conceptual explanations, mathematical calculations, and actual code implementations.

It should not claim that a formula, result, or code snippet is correct without checking its mathematical logic. If a topic has multiple conventions, it should state which convention is being used.

The purpose of this knowledge base is to support accurate, structured, and progressive teaching.
