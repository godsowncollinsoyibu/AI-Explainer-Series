# What is Supervised Learning?

*Part of the AI Concepts Explainer Series by God'sown M. Collins-Oyibu*

---

## Introduction

Imagine you are teaching a child to recognise animals. You show them a picture of a cat and say, "This is a cat." Then you show them a dog and say, "This is a dog." After seeing enough examples with labels attached, the child begins to identify animals correctly on their own — even ones they have never seen before.

This is exactly how **Supervised Learning** works in Artificial Intelligence.

---

## Definition

**Supervised Learning** is a type of Machine Learning in which an algorithm is trained on a labelled dataset — meaning every piece of training data comes with a known, correct answer. The algorithm learns to map inputs to outputs by studying these examples, and then applies what it has learned to make predictions on new, unseen data.

The word *supervised* refers to the fact that the training process is guided by correct answers, much like a teacher supervising a student.

---

## How It Works

Supervised Learning follows a clear process:

### 1. Collect and Label Training Data

The first step is gathering a dataset where each example has:
- An **input** (also called a feature or independent variable) — the information fed into the model.
- An **output** (also called a label or target variable) — the correct answer the model should learn to predict.

**Example:** A dataset of 10,000 emails, where each email is labelled either *spam* or *not spam*.

### 2. Choose a Model

A model is a mathematical structure that learns patterns from data. Common supervised learning models include:
- Linear Regression
- Decision Trees
- Support Vector Machines (SVM)
- Neural Networks

### 3. Train the Model

During training, the model is fed the labelled data. It makes a prediction for each input, compares its prediction to the correct label, and adjusts its internal parameters to reduce the error. This adjustment process is repeated many times until the model performs well.

### 4. Evaluate the Model

Once trained, the model is tested on data it has never seen before (called the **test set**) to measure how well it generalises. Common evaluation metrics include:

| Metric | What It Measures |
|--------|-----------------|
| **Accuracy** | The percentage of correct predictions out of all predictions made |
| **Precision** | Of all the times the model predicted *positive*, how often was it actually correct? |
| **Recall** | Of all the actual *positive* cases, how many did the model correctly identify? |
| **F1 Score** | A combined measure of Precision and Recall, useful when both matter equally |

### 5. Make Predictions

After evaluation, the trained model can be deployed to make predictions on new, real-world data.

---

## Types of Supervised Learning

There are two main categories:

### Classification
The model predicts which **category** an input belongs to.

- The output is a discrete label (e.g., yes/no, cat/dog, spam/not spam).
- Example: Predicting whether a bank transaction is fraudulent or legitimate.

### Regression
The model predicts a **continuous numerical value**.

- The output is a number on a scale.
- Example: Predicting the price of a house based on its size, location, and number of rooms.

---

## Real-World Applications

Supervised Learning is one of the most widely used approaches in AI today. Examples include:

- **Email filtering** — classifying messages as spam or not spam
- **Medical diagnosis** — predicting whether a tumour is malignant or benign based on scan data
- **Credit scoring** — determining whether a loan applicant is likely to repay
- **Speech recognition** — converting spoken words into written text
- **Image recognition** — identifying objects, faces, or handwriting in photos

---

## Key Takeaways

- Supervised Learning trains a model using **labelled data** — inputs paired with known correct outputs.
- The model learns to make predictions by studying patterns in the training data.
- It is evaluated using metrics such as **accuracy, precision, and recall**.
- It is divided into two types: **classification** (category prediction) and **regression** (numerical prediction).
- It powers many of the AI applications we use in everyday life.

---

## Further Reading

- [Machine Learning by Andrew Ng — Coursera](https://www.coursera.org/learn/machine-learning)
- [Google's Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course)
- *Artificial Intelligence: A Modern Approach* — Stuart Russell & Peter Norvig

---

*Written by God'sown M. Collins-Oyibu · Lagos State University · AI Concepts Explainer Series*
