# 1. Overview

In this lesson, we explore two major architectures for large language models (LLMs):

- Encoders
- Decoders

These architectures correspond to two core capabilities of language models:

- Embedding (Encoders)
- Text Generation (Decoders)

Both encoders and decoders are built upon a fundamental component called the Transformer, introduced in the landmark paper "Attention Is All You Need" (2017).

# 2. Transformer Architecture

All modern LLMs are based on the Transformer architecture.\
It revolutionized Natural Language Processing (NLP) by introducing the concept of attention, which allows models to focus on relevant parts of the input sequence.

🔹 Transformers are the backbone of encoders, decoders, and encoder-decoder models.

# 3. Model Size

- The size of a model refers to the number of trainable parameters.
- Model size increases by orders of magnitude, not linearly.
- Decoder models tend to be much larger than encoders.
- Large models generally perform better at text generation, while encoders are efficient and sufficient for embedding tasks.

# 4. Encoders

## Purpose

Encoders are designed to embed text, i.e., to convert a sequence of words into vector representations that capture the semantics (meaning) of the text.

## Example

In a BERT-style model:

- Input: "They sent me a"
- Output: A vector representation for each word, plus one for the entire sentence.

## Applications

Encoders are widely used for:

- Text classification
- Regression
- Semantic search / Vector search

Example: Semantic Search

- Encode all documents in a corpus into embeddings.
- Store them in an index.
- Encode an input query.
- Compare embeddings to find the most similar documents.

# 5. Decoders

## 1. Overview
Decoding is the process by which **Large Language Models (LLMs)** generate text from probability distributions over vocabulary words.  
It determines **how words are selected** during generation and **shapes the final text output**.

## Purpose

Decoders are designed for text generation.\
They take a sequence of tokens and predict the next token based on the probability distribution of the vocabulary.


## How It Works

- The model receives an input sequence.
- It generates the next token.
- The generated token is appended to the input sequence.
- Steps 1–3 are repeated until the full output is generated.

⚙️ A decoder produces one token at a time, making text generation computationally expensive for large models.

## 2. 🔄 How Decoding Works

-  **Step-by-Step Generation**  
   - LLMs generate text **one word (token) at a time**.  
   - Each step produces a **probability distribution** over all vocabulary words.  
   - The chosen word is **appended to the input**, and the process repeats.  
   - The model stops when it selects the **EOS (End Of Sequence)** token.

-  **Key Idea**  
   - Text generation is **iterative and sequential**, not simultaneous.  
   - Models don’t produce full sentences at once — each word depends on the previous context.

---

## 3. 🧩 Decoding Strategies

### **Greedy Decoding**
- Selects the **highest probability** word at each step.  
- Deterministic — always produces the same output for the same input.  
- Example:  

```yaml

Input: I wrote to the zoo to send me a pet. They sent me a—
Output: I wrote to the zoo to send me a pet. They sent me a dog.

```

- Produces **safe and factual outputs**, but can be repetitive or lack creativity.

---

### **Sampling-Based Decoding (Non-Deterministic)**
- Instead of always picking the most likely word, **randomly samples** from the probability distribution.  
- Introduces **diversity and creativity** in the generated text.  
- Example output:  

```yaml

I wrote to the zoo to send me a pet. They sent me a small red panda.

```


---

## 4. 🌡️ Temperature Parameter

The **temperature** controls the randomness of sampling-based decoding.

| Temperature | Effect | Behavior |
|--------------|---------|-----------|
| ↓ Low | Peaks the distribution around high-probability words | Output becomes more deterministic (closer to greedy decoding) |
| ↑ High | Flattens the distribution (more even probabilities) | Output becomes more diverse and creative |

**Key Point:**  
- Temperature changes the *spread* of probabilities, **not the ranking**.  
- The most likely word remains the most likely, but less likely words get higher weight as temperature increases.

---

## 5. 🧮 Common Decoding Methods

| Method | Description | Use Case |
|--------|--------------|----------|
| **Greedy Decoding** | Always pick the word with the highest probability. | Factual, deterministic responses. |
| **Nucleus Sampling (Top-p)** | Samples only from a subset of words that make up the top portion *p* of total probability mass. | Balanced creativity and coherence. |
| **Beam Search** | Generates multiple sequences simultaneously and prunes low-probability ones. | Produces high-probability, well-formed sequences (used in translation, summarization). |

---



# 6. Encoder-Decoder Models

## Purpose

These models combine the strengths of both encoders and decoders.\
They are primarily used for sequence-to-sequence tasks, such as machine translation.

## How It Works

- Encoder: Processes the input sequence (e.g., English text) and produces embeddings.
- Decoder: Generates the target sequence (e.g., translated text) one token at a time using the encoder’s embeddings.

## Example

- Input: English tokens
- Encoder → produces embeddings
- Decoder → generates translated output token by token
- Each new token is fed back into the decoder to produce the next one.

# 7. Model Type Comparison

| Task / Capability            | Encoder | Decoder | Encoder-Decoder |
|------------------------------|:--------:|:--------:|:----------------:|
| Text Embedding               | ✅ Yes   | ❌ No    | ✅ Yes (via Encoder) |
| Text Generation              | ❌ No    | ✅ Yes   | ✅ Yes |
| Classification / Regression  | ✅ Yes   | ❌ No    | ✅ Yes |
| Translation (Seq2Seq)        | ❌ No    | ✅ Yes (Limited) | ✅ Yes |
| Semantic Search              | ✅ Yes   | ❌ No    | ✅ Yes |

---



