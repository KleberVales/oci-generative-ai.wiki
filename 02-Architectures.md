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

## Purpose

Decoders are designed for text generation.\
They take a sequence of tokens and predict the next token based on the probability distribution of the vocabulary.

## Examples

- GPT-4
- LLaMA
- Cohere Command Model

## How It Works

- The model receives an input sequence.
- It generates the next token.
- The generated token is appended to the input sequence.
- Steps 1–3 are repeated until the full output is generated.

⚙️ A decoder produces one token at a time, making text generation computationally expensive for large models.

## Capabilities

Decoders can:

- Generate fluent text
- Answer questions
- Engage in dialogue
- Perform reasoning and summarization

Note: Decoders are not typically used for embeddings — that’s the job of encoders.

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




