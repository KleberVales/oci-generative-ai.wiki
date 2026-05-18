# Overview
In previous lessons, we explored **prompting** as a way to affect the model's distribution over vocabulary words.  
In this lesson, we discuss a more significant method: **training**, which directly changes the model's parameters and, therefore, its distribution over words.


# Prompting vs. Training

### Prompting
- Involves **changing the input** to a large language model (LLM).
- The model’s **parameters remain fixed**.
- **Highly sensitive** — small changes in the prompt can cause large variations in output.
- **Limited impact**: cannot fundamentally alter how the model generates text.

### Training
- Involves **modifying the parameters** of the model.
- Enables **more substantial and lasting changes** to the model’s behavior.
- Used when prompting alone is insufficient — for example, in **domain adaptation** (using a model trained on one domain in a completely new one).


# What Happens During Training

At a high level, training is the process of:

1. Giving the model an input.
2. Having it predict an output (e.g., a sentence completion or an answer).
3. Comparing its output to the correct answer.
4. **Adjusting model parameters** to reduce the error.

As parameters are altered, the **distribution over words** changes — ideally improving model performance for the target domain or task.


# Major Training Approaches

There are several ways to modify or train a model’s parameters.  
The four main methods discussed are:

### 3.1 Fine-Tuning (Full Fine-Tuning)
- Common method around **2019** for adapting models like **BERT**.
- Uses a **pre-trained model** and a **labeled dataset** for a specific task.
- **All parameters** of the model are updated during training.
- Produces good task-specific performance but is **computationally expensive**, especially for large models.


### 3.2 Parameter-Efficient Fine-Tuning (PEFT)
Because full fine-tuning is costly, more efficient alternatives have been developed.

- Only a **small subset of parameters** is trained, or **a few new parameters** are added to the model.
- Reduces computation and memory cost.

Example: LoRA (Low-Rank Adaptation)

Keeps the base model’s parameters **frozen**.
Adds **small trainable matrices (low-rank adapters)** that are optimized during training.
Efficient and popular for domain adaptation.

### 3.3 Soft Prompting

A low-cost training method conceptually different from LoRA.
Adds **trainable parameters to the prompt itself**, acting like **specialized learned tokens**.
These “soft prompts” are **initialized randomly** and fine-tuned during training.
Unlike standard prompts (fixed text), **soft prompts are learned** parameters that guide the model toward specific tasks.

### 3.4 Continual Pretraining

- Similar to fine-tuning in that it changes **all model parameters**, but:
  - Does **not require labeled data**.
  - Trains the model to **predict the next word** using any available text data.

- Effective for **domain adaptation** — for example:
  - Adapting a general-purpose model to a **scientific domain** by feeding it millions of sentences from scientific literature.

- **Expensive** because it modifies the entire model.

# Cost Considerations

The cost of training depends on multiple factors:

- Model size (number of parameters)
- Duration of training
- Volume and type of training data
- Hardware (GPU type, quantity, precision)

### General Cost Insights

| Task Type | Description | Relative Cost | Hardware Requirement |
|------------|--------------|----------------|----------------------|
| **Text Generation** | Running inference on trained LLMs | Low | 1 GPU (7B model) / 8–16 GPUs (150B+ model) |
| **Parameter-Efficient Fine-Tuning** | Training small subsets or adapters | Moderate | Few GPUs, few hours |
| **Full Fine-Tuning** | Updating all parameters on labeled data | High | Many GPUs, several days |
| **Continual Pretraining** | Updating all parameters on unlabeled data | Very High | Hundreds to thousands of GPUs, many days |

# Research Highlight: *Cramming*

A paper called **"Cramming"** explores how much can be achieved under **extreme resource constraints**:

- Scenario: **1 GPU and 24 hours** to train a model.
- Demonstrates how far model performance can go with minimal compute.
- Useful reading for understanding **efficiency trade-offs** in model training.

