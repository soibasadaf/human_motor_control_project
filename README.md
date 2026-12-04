## Machine Learning Algorithms on Human Control(precision) Data from Archery 

## Objective

To understand how ML algorithms behave when data comes from environmental and human performance variables, focusing not only on prediction accuracy but on how machine learning models predict arrow impact under realistic variations.

## Problem Statement

In real world sports environments, performance depends on many interacting factors. This project aims to simulate these conditions and evaluate whether classical machine learning models can learn meaningful relationships between shooting conditions and arrow outcomes.

## Motivation

To study machine learning in a messy human system where variability and uncertainty are unavoidable, dealing with hidden states, uncertainty, failure analysis, and understanding where and why models fail when assumptions break.

## Research Question

How does machine learning behave when learning from a human performance system where variability and uncertainty are unavoidable?

What hidden structure generates the observations?

How do we infer hidden reality from noisy observations and use that understanding to make better predictions?

## Objectives

* Build a synthetic human-performance dataset with controlled simulation grounded in real variability patterns.
* Study observable data and measurements, inference systems, hidden state estimation, and prediction.
* Analyze prediction confidence, uncertainty, and failure behavior.
* Understand what happens when ML model assumptions break.

## Approach

Build a synthetic dataset that simulates real-world archery conditions using controlled variability patterns.
Use observable data and measurements to train classical machine learning models and evaluate how they learn, predict, and behave under different conditions.
Analyze model performance by studying prediction behaviour, failure cases, and the hidden structures behind observed data.


## Dataset Design

### 1. Dataset Overview

The project uses a synthetically generated, shot-level archery dataset designed to simulate tournament-like performance conditions.

Rather than treating each shot as an independent observation, the dataset models an archer as a dynamic system whose physical condition, motor control, psychological pressure, and environmental context influence shot outcomes over time.

The dataset is synthetic, not collected from real athletes. Its purpose is to create a controlled environment for studying how machine learning algorithms interpret complex, interdependent and temporally evolving human-performance data.

### 2. Conceptual Design


```mermaid
flowchart TD
    A["Archer's Internal State<br/>Fatigue · Recovery · Experience"]
    B["Physical & Motor Mechanisms<br/>Tremor · Release Stability · Alignment"]
    C["Contextual Influences<br/>Pressure · Wind · Competitive Conditions"]
    D["Shot Outcome<br/>Arrow Distance from Center"]

    A --> B
    B --> C
    C --> D

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    style B fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    style C fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    style D fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:2px
```


The dataset follows four interconnected layers:

**Latent State → Physical Mechanisms → Environmental Context → Performance Output**

- **Latent State:** Represents the archer's underlying condition, including fatigue, recovery, experience and performance consistency.
- **Physical Mechanisms:** Represents the physical and motor-control effects associated with the archer's current state, such as tremor, release instability and alignment variation.
- **Environmental Context:** Represents external influences such as wind and competitive pressure.
- **Performance Output:** Represents the observable result of the shot.

The central idea is that shot performance is not determined by a single variable. It emerges from interactions between multiple internal and external mechanisms.

### 3. Feature Architecture

Features are organized according to their role in the simulated performance system.

| Feature group | Representative variables |
|---|---|
| Archer state | Fatigue, recovery time, experience |
| Physiological response | Heart-rate change, tremor |
| Motor control | Release-angle error, bow-alignment variability, anchor variation |
| Psychological context | Pressure, skill consistency |
| Environmental context | Wind |
| Temporal history | Previous score, accumulated performance state |
| Target | Arrow distance from center |

### 4. Dataset Versions

**V1 – Baseline System**

The first version establishes the initial synthetic performance system, with interconnected physical, psychological and environmental variables.

**V2 – Extended State Dynamics**

The second version introduces an extended fatigue and recovery representation inspired by the Banister fitness-fatigue model, alongside modifications to the underlying state dynamics.
The purpose of maintaining two versions is to examine how changes in the data-generating mechanism affect model behaviour, predictive performance and the ability to capture underlying relationships.

### 5. Target Variable

The prediction target is:
`Arrow distance from center (cm)`
This represents the distance between the arrow's impact point and the centre of the target.
A smaller value indicates greater precision.
The prediction task is therefore framed as a regression problem rather than a classification problem.

## Machine Learning Pipeline

Problem Definition → Synthetic Data Generation → Data Analysis → Feature Engineering → ML Model Training → Evaluation → Interpretation → Failure Analysis → Insights → Improvement

## Experiments

## Evaluation

## Results

## Project Structure

## Technologies Used

## Future Work

## Author / Learning Journey
