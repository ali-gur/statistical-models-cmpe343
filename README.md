# CMPE343 Mini Project: Probabilistic Computing for Engineers

This repository showcases a multi-part project exploring probabilistic reasoning and statistical inference through practical applications. The work is part of *CMPE343: Introduction to Probability and Statistics for Computer Engineers*.

---

## 🔍 Project Overview

The project consists of three distinct parts, each combining theoretical understanding with hands-on Python implementations using `NumPy`, `Pandas`, and basic statistical modeling:

---

### 🧠 Part 1: Bigram Language Model

A simple probabilistic language model is built using bigrams extracted from a corpus of 1000 sentences. The model learns the probability of word transitions (`P(w2|w1)`) and uses them to:
- Generate new sentences starting from a `<|start|>` token.
- Compute the probability of both generated and user-defined sentences.
- Compare sentence probabilities using log-likelihood.

---

### 🐛 Part 2: Sandworm Detection Simulation (Inspired by *Dune*)

This simulation models how sandworms on the fictional planet Arrakis detect rhythmic movements:
- **Arrival Time Modeling:** Uses the exponential distribution to model detection time.
- **Hypothesis Testing:** Compares different rhythmic patterns to test detection sensitivity.
- **Naive Bayes Classifier:** Predicts worm detection based on vibration amplitude and proximity, using real experiment data.
- **Generalization Testing:** Evaluates model performance on external experimental data.

---

### 🧮 Part 3: Monte Carlo Estimation in Data Center Operations

This task models server failure rates in a data center as a function of:
- Average temperature
- Server load
- Cooling efficiency

These variables are assumed to follow a **multivariate normal distribution**. The project:
- Defines a custom function `g(x)` over these variables.
- Estimates its expected value `E[g(x)]` using Monte Carlo sampling.
- Computes confidence intervals for estimates.
- Performs a **pooled t-test** to compare estimates from different sample sizes.

---

## 📁 Contents

- `CMPE343.ipynb` – The main notebook with full code for all three tasks.
- `CMPE343.pdf` – Final report detailing methodology, analysis, and results.
- `CMPE_343_Mini_Project.pdf` – Project specification and problem descriptions.