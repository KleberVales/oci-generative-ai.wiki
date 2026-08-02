# 1. OCI Generative AI

## 1.1 Overview

OCI Generative AI Service is a fully managed, serverless AI service that provides access to a set of customizable large language models (LLMs) through a single API.  
It allows developers to easily build generative AI applications without managing infrastructure or complex model setups.

## 1.2 Key Characteristics

- Choice of Pre-Trained Foundational Models
- Flexible Fine-Tuning
- Dedicated AI Clusters

Each feature contributes to flexibility, scalability, and security when deploying generative AI solutions.

# 2. Pre-Trained Foundational Models

## 2.1 Overview

Pre‐Trained: The model has already been trained before; using huge datasets; the internet, books, articles, code, etc.

Foundational Models: Because it serves as the foundation for: Chat Models, Code Models, Vision Models, Multimodal Models, Embedding Models, Reasoning Models.

The service provides two main types of models:

The OCI Generative AI Service offers pre-trained chat models that allow users to build conversational AI applications using a fully managed, serverless service.

These models interpret tokens (not words or characters) and generate natural, context-aware responses.

## 2.2 Chat Models

A Chat Model is a Large Language Model (LLM), usually of decoder-only architecture, trained and optimized specifically for conversation—that is, to follow instructions, maintain context across multiple message exchanges (multi-turn), and generate coherent responses in natural language.

Key Features

Built for: conversation, instruction following, and context retention.
Supports multi-turn chat—that is, it "remembers" previous prompts and responses within the same conversation (via conversation history passed in context).

**Available Models:**
| Model | Provider | Max Tokens | Description |
|--------|-----------|-------------|--------------|
| **Command-R** | Cohere | 16K | Entry-level, cost-efficient model for general chat use. |
| **Command-R+** | Cohere | 128K | More powerful model, supports longer contexts and larger workloads. |
| **Llama 3-70B Instruct** | Meta | Varies | Advanced instruction-tuned model for complex prompts. |

## 2.3 Embedding Models

# 3. Training OCI

## 3.1 Train an LLM From Scratch
## 3.2 Three Ways to Customize LLMs

### 3.2.1 In-Context Learning (ICL) / Few-Shot Prompting
### 3.2.2 Fine-Tuning
### 3.2.3 Retrieval Augmented Generation (RAG)

# 4. Dedicated AI Clusters

## 4.1 Overview
## 4.2 Cluster Unit Types
## 4.3 Cluster Sizing Requirements
## 4.4 Pricing Model

# 5. Prompt Engineering

# 6. OCI Generative AI Security

## 6.1 Core Principle
## 6.2 Dedicated AI Clusters
## 6.3 Integration with OCI Security Services

