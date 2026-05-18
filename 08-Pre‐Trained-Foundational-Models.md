**Pre‐Trained:** The model has already been trained before; using huge datasets; the internet, books, articles, code, etc.

**Foundational Models:** Because it serves as the foundation for: chatbots, translation, code generation, summarization, AI agents, computer vision, copilots, multimodal systems.

The service provides **two main types of models**:

# Chat Models
- Built for **conversation**, **instruction following**, and **context retention**.  
- Support **multi-turn chat** — they remember previous prompts and responses.

**Available Models:**
| Model | Provider | Max Tokens | Description |
|--------|-----------|-------------|--------------|
| **Command-R** | Cohere | 16K | Entry-level, cost-efficient model for general chat use. |
| **Command-R+** | Cohere | 128K | More powerful model, supports longer contexts and larger workloads. |
| **Llama 3-70B Instruct** | Meta | Varies | Advanced instruction-tuned model for complex prompts. |

# Overview
The **OCI Generative AI Service** offers **pre-trained chat models** that allow users to build conversational AI applications using a **fully managed**, **serverless** service.  
These models interpret **tokens** (not words or characters) and generate natural, context-aware responses.

---

# Tokens Explained

- **Tokens** are the smallest units LLMs understand.  
- A token can be:
  - A word (`apple`)
  - Part of a word (`friend` + `ship`)
  - A punctuation mark (`.` `,` `’`)

## Tokenization Example:
Sentence:  
> “Many words map to one token, but some don’t, indivisible.”

After tokenization → **15 tokens**, **10 words**

- Common words → 1 token each  
- Rare words → 2–3 tokens (e.g., “indivisible” → “indi” + “visible”)  
- Punctuation marks → also counted as tokens  

---

# Available Chat Models

## **Command-R-Plus**
- High-performance, instruction-following **conversational model**  
- **Prompt limit:** 128,000 tokens  
- **Response limit:** 4,000 tokens  
- **Best for:**  
  - Q&A  
  - Information retrieval  
  - Sentiment analysis  
  - General-purpose chat  
- **Note:** More powerful but **higher cost**

---

## **Command-R-16k**
- Smaller, faster, and **more cost-effective** version of Command-R-Plus  
- **Prompt limit:** 16,000 tokens  
- **Response limit:** 4,000 tokens  
- **Best for:**  
  - Speed-sensitive tasks  
  - Lower-cost chat applications  

---

## **Llama 3.1 (Meta)**
- Available in **two sizes:**
  - **70B parameters**
  - **400B parameters** (largest publicly available model)  
- **Prompt limit:** 128,000 tokens  
- **Response limit:** 128,000 tokens  
- **Best for:**  
  - **Complex enterprise-level applications**

---

# Adjustable Parameters

You can **customize** model behavior by tuning several parameters:

## **Maximum Output Tokens**
Defines the **maximum number of tokens** generated in the response.

## **Preamble Override**
Sets or overrides the **initial system message** that defines the model’s tone or behavior.

Example:  
- Default preamble → neutral assistant style  
- Custom preamble → “Answer in a pirate tone” 🏴‍☠️  
- Result → Output changes tone accordingly  

---

# Temperature

Controls **randomness** and **creativity** of responses.  
Determines how the model selects the next token.

| Temperature | Behavior | Example |
|--------------|-----------|----------|
| 0 | Deterministic (always same answer) | “The sky is blue.” |
| 1 | Creative and varied | “The sky is the limit.” / “The sky is red.” |

Higher temperature → **more variety**, **less predictable**

---

# Top-K and Top-P Sampling

## **Top-K**
Limits selection to the **top K most probable tokens**.

**Example:**  
Sentence → “The name of that country is the …”  
If `Top K = 3`, the model only chooses among:  
- “United”, “Netherlands”, “Czech”  

---

## **Top-P (Nucleus Sampling)**
Limits selection based on **cumulative probability** instead of fixed count.  

**Example:**  
If `Top P = 0.15`, picks tokens whose total probability ≤ 15%.  
- “United” + “Netherlands” → included (sum = 14.7%)  
- “Czech” → excluded  

You can combine **Top-K** and **Top-P** for fine control.

---

# Frequency and Presence Penalties

Used to **reduce repetition** and make responses more **natural**.

| Parameter | Description | Effect |
|------------|--------------|--------|
| **Frequency Penalty** | Penalizes tokens based on how often they appear | The more frequent → lower probability next time |
| **Presence Penalty** | Penalizes tokens that appeared at least once | Avoids repeating same topics |

---

# Summary

| Feature | Description |
|----------|--------------|
| **Command-R-Plus** | 128K tokens prompt, advanced conversational capabilities |
| **Command-R-16K** | 16K tokens prompt, faster & cheaper |
| **Llama 3.1** | 70B & 400B parameter models, for enterprise use |
| **Temperature** | Controls creativity |
| **Top-K / Top-P** | Control randomness and probability range |
| **Frequency / Presence Penalty** | Reduce repetition |
| **Preamble Override** | Customize tone and behavior |

---

## Key Takeaways
- Tokens are the fundamental unit of understanding for LLMs.  
- OCI Generative AI supports multiple **chat models** for diverse use cases.  
- You can **fine-tune behavior** using parameters such as:
  - `temperature`
  - `top_p`
  - `top_k`
  - `frequency_penalty`
  - `presence_penalty`
  - `preamble_override`
- The right configuration depends on **accuracy**, **creativity**, and **cost needs**.



---

# Embedding Models

**Definition:**  
Embeddings convert text into **numerical vector representations** that capture **semantic meaning**.

**Available Models:**
| Model | Description | Language Support |
|--------|--------------|------------------|
| **Embed English** | Optimized for English-language embeddings. | English |
| **Embed Multilingual** | Supports cross-language understanding. | 100+ languages |

This page summarizes the concepts and embedding models presented in the OCI Generative AI lesson. It is designed to help with certification preparation and practical understanding.

## 1. What Are Embeddings?

- **Embeddings are numerical vector representations of text**
- Text can be:
  - A word
  - A phrase
  - A sentence
  - A paragraph
  - An entire document
- **Embeddings enable computers to understand relationships between pieces of text through numbers**

## 2. How Encoders Create Embeddings

Encoders in LLM architectures:
- Receive text tokens
- Convert them into vectors (embeddings)
- Produce:
  - A vector for each token
  - A vector for the entire sentence
- This is foundational for sequence-to-sequence (seq2seq) tasks such as translation

## 3. Embeddings in Translation (Encoder–Decoder Overview)

**Example:** Translating English → Hebrew
- The encoder transforms English tokens into embeddings
- The decoder receives the embeddings and generates translated text token by token
- Embeddings serve as the internal "language" that models use to understand relationships and meaning

## 4. Word Embeddings and Semantic Properties

- Word embeddings capture properties of words
- **Example:** Mapping words like kitten, cat, puppy, dog, lion, elephant using attributes such as:
  - Age
  - Size
- Actual embeddings use many dimensions, not just two
- A word like "puppy" may map to dozens or hundreds of numeric values (vector dimensions)

## 5. Numerical Similarity

Because embeddings are numeric vectors, we can measure similarity using:
- **Cosine Similarity**

A measure that assesses how similar two vectors are by the angle between them, ignoring their size (magnitude).

- **Dot Product Similarity**

The dot product between two vectors measures a combination of direction and magnitude.

**Key concept:**
- Numerically similar embeddings are semantically similar
- This allows grouping text by meaning, not by exact matching

## 6. Clustering Example

Embeddings naturally form clusters such as:
- Animals
- Fruits
- Cities

**Example:**
- "Puppy" is closer numerically to "dog" than to "New York" or "strawberry"
- If a new word like tiger appears, its embedding will land near the animal cluster, especially near cats

## 7. Sentence Embeddings

- Sentence embeddings map entire sentences into vectors
- **Similar sentences → similar vectors**
- **Different sentences → different vectors**

**Example:**
- "Canine companions say" is closer to "woof" (dogs)
- "Feline friends say" is closer to "meow"

Embeddings let us compare:
- Words ↔ sentences
- Sentences ↔ paragraphs
- Any text ↔ any text

## 8. Why Are Embeddings Useful?

**Main use cases:**
- Translation (seq2seq)
- Semantic search
- Text classification
- Text clustering
- **Retrieval-Augmented Generation (RAG)** — the most important

## 9. Embeddings in RAG (Retrieval-Augmented Generation)

**RAG solves a major LLM limitation:**
- LLMs cannot access private organizational data by default

**RAG workflow:**
- Break documents into chunks
- Create embeddings for each chunk
- Store them in a vector database
- A user query is also converted into an embedding
- The vector DB finds the most similar content using nearest-neighbor search
- Relevant content is inserted into the prompt
- The LLM answers using:
   - Retrieved private data
   - Its existing knowledge

**Good embeddings = good retrieval = good RAG performance**

## 10. Embedding Models Available in OCI Generative AI

OCI uses Cohere embedding models.

### cohere.embed-english
- Converts English text into embeddings
- 1,024-dimensional vectors
- Supports up to 512 tokens per input

### cohere.embed-english-lite
- Smaller, faster English model
- 384-dimensional vectors
- Still supports 512 tokens per input

### cohere.embed-multilingual
- Supports 100+ languages
- **Use cases:**
  - Semantic search
  - Cross-language search (French query → English documents)
  - Classification
  - Clustering
- 1,024-dimensional vectors
- Max 512 tokens

## 11. Next-Generation Model: Cohere Embed v3

**Key improvements:**
- Better quality scoring
- Better topic matching
- Ranks highest-quality documents first
- Major improvements for RAG retrieval
- Recommended whenever possible

**Dimensions:**
- Standard v3: 1,024-dim vectors
- v3-lite: 384-dim vectors (smaller/faster variant)
- Max input per embedding: 512 tokens

## 12. Previous-Generation Models

- OCI also still supports older Cohere models
- 1,024-dimensional embeddings
- 512-token limit per input

## 13. Input Size Limits

When using the Embeddings API in OCI:
- **Max 96 inputs per request**
- **Each input must be < 512 tokens**
- You can embed:
  - Single sentences
  - Multiple paragraphs
  - Files with multiple lines

## Summary

This lesson covered:

- What embeddings are
- How encoders create vector representations
- Semantic and numerical similarity
- Word and sentence embeddings
- Clustering and meaning relationships
- How embeddings power RAG systems

**Embedding models available in OCI Generative AI:**
- English
- English-lite
- Multilingual
- Embed v3
- Light models
- Older-generation models
- Dimensionality and token limits

These concepts are critical for the OCI Generative AI certification, especially in sections related to:
- RAG
- Semantic search
- Embedding architecture
- Embedding model capabilities

---
