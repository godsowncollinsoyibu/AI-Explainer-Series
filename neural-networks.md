# What are Neural Networks?

*Part of the AI Concepts Explainer Series by God'sown M. Collins-Oyibu*

---

## Introduction

The human brain contains roughly 86 billion neurons — tiny cells that send electrical signals to one another, forming complex networks that allow us to think, learn, and make decisions. Scientists and engineers looked at this biological system and asked: *what if we could model something similar in software?*

The result is the **Artificial Neural Network** — one of the most powerful and widely used tools in modern Artificial Intelligence.

---

## Definition

A **Neural Network** (formally, an Artificial Neural Network or ANN) is a computational model inspired by the structure of the human brain. It consists of layers of interconnected nodes — called **neurons** or **units** — that process information, learn patterns from data, and produce outputs such as predictions, classifications, or generated content.

Neural Networks form the foundation of **Deep Learning**, which is the technology behind voice assistants, facial recognition, language models, and self-driving cars.

---

## Structure of a Neural Network

Every neural network is organised into three types of layers:

### 1. Input Layer

This is where data enters the network.

- Each node in the input layer represents one feature of the data.
- **Example:** For an image of 28×28 pixels, the input layer would have 784 nodes — one for each pixel.

No computation happens here. The input layer simply receives and passes data forward.

### 2. Hidden Layers

These are the layers between the input and output. This is where the actual learning takes place.

- Each hidden neuron receives inputs, applies a mathematical transformation, and passes the result to the next layer.
- A network can have one hidden layer or many — networks with many hidden layers are called **Deep Neural Networks**.
- Each layer learns increasingly complex patterns. Early layers might detect edges or colours in an image; deeper layers detect shapes, then faces, then entire objects.

### 3. Output Layer

This is where the network produces its final result.

- For a **classification task**, each output node represents a possible category. The node with the highest value is the predicted class.
- For a **regression task**, there is typically one output node producing a numerical value.

---

## How a Neural Network Learns

### Weights and Biases

Each connection between neurons has a **weight** — a number that determines how strongly one neuron influences the next. Each neuron also has a **bias**, which shifts its output. During training, the network adjusts these weights and biases to improve its predictions.

### Activation Functions

After a neuron receives and sums its inputs, it passes the result through an **activation function** — a mathematical formula that decides whether and how strongly the neuron should "fire" (activate).

Common activation functions include:

| Function | Description | Common Use |
|----------|-------------|------------|
| **ReLU** (Rectified Linear Unit) | Outputs the input if positive, otherwise outputs zero | Hidden layers |
| **Sigmoid** | Squashes output to a value between 0 and 1 | Binary classification output |
| **Softmax** | Converts outputs into probabilities that sum to 1 | Multi-class classification output |

Without activation functions, a neural network would simply be a linear equation and could not learn complex patterns.

### Training: Forward and Backward Propagation

Neural networks learn through a two-step cycle repeated thousands of times:

**Step 1 — Forward Propagation:**
Data passes through the network layer by layer. The network makes a prediction based on its current weights.

**Step 2 — Backward Propagation (Backpropagation):**
The prediction is compared to the correct answer. The difference is called the **loss** (or error). The network works backwards through its layers, calculating how much each weight contributed to the error and adjusting them to reduce it. This adjustment process uses an algorithm called **Gradient Descent**.

This cycle — predict, measure error, adjust — is repeated until the network performs accurately.

---

## Types of Neural Networks

Different architectures are designed for different tasks:

| Type | Full Name | Best Used For |
|------|-----------|---------------|
| **ANN** | Artificial Neural Network | General tabular data, basic classification |
| **CNN** | Convolutional Neural Network | Image recognition, computer vision |
| **RNN** | Recurrent Neural Network | Sequential data — text, speech, time series |
| **Transformer** | Transformer Network | Natural Language Processing (NLP), language models like GPT |

---

## Real-World Applications

Neural Networks are behind many technologies we interact with daily:

- **Image recognition** — unlocking your phone with your face
- **Natural language processing** — chatbots, translation tools, and AI writing assistants
- **Medical imaging** — detecting tumours in X-rays and MRI scans
- **Recommendation systems** — Netflix suggesting what to watch next
- **Self-driving vehicles** — processing camera and sensor data in real time
- **Speech recognition** — converting spoken words to text (e.g., Siri, Google Assistant)

---

## Key Takeaways

- A Neural Network is a computational model inspired by the human brain, built from layers of interconnected neurons.
- It consists of three layer types: **input**, **hidden**, and **output**.
- Neurons apply **activation functions** to introduce complexity and enable pattern learning.
- Networks learn by adjusting **weights** through **forward propagation** and **backpropagation**.
- Different architectures (CNN, RNN, Transformer) are suited to different types of data and tasks.
- Neural Networks power the most advanced AI applications in use today.

---

## Further Reading

- [3Blue1Brown — Neural Networks (YouTube Series)](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)
- [Deep Learning Specialisation — Andrew Ng, Coursera](https://www.coursera.org/specializations/deep-learning)
- *Deep Learning* — Ian Goodfellow, Yoshua Bengio & Aaron Courville (free at [deeplearningbook.org](https://www.deeplearningbook.org))

---

*Written by God'sown M. Collins-Oyibu · Lagos State University · AI Concepts Explainer Series*
