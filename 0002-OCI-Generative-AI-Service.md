# 1. OCI Generative AI

## 1.1 Overview
## 1.2 Key Characteristics

# 2. Pre-Trained Foundational Models

## 2.1 Overview
## 2.2 Chat Models
## 2.3 Embedding Models
### 2.3.1 Embedding Models Available in OCI Generative AI
### 2.3.2 Numerical Similarity
### 2.3.3 Clustering Example
### 2.3.4 Input Size Limits

# 3. Training OCI

## 3.1 Train an LLM From Scratch
## 3.2 Three Ways to Customize LLMs
### 3.2.1 In-Context Learning (ICL) / Few-Shot Prompting
### 3.2.2 Fine-Tuning
### 3.2.3 Retrieval Augmented Generation (RAG)

# 4. Dedicated AI Clusters

## 4.1 Overview
## 4.2 Cluster Unit Types
### 4.2.1 Large Cohere Dedicated
### 4.2.2 Small Cohere Dedicated
### 4.2.3 Embed Cohere Dedicated
### 4.2.4 Large Meta Dedicated

## 4.3 Cluster Sizing Requirements
### 4.3.1 Cohere Command R+ (08-2024)
### 4.3.2 Cohere Command R (08-2024)
### 4.3.3 Meta Llama Models
### 4.3.4 Cohere Embedding Models

## 4.4 Pricing Model
### 4.4.1 Fine-tuning Calculations
### 4.4.2 Hosting Calculations
### 4.4.3 Total Monthly Unit Usage
### 4.4.4 Cost Calculation

# 5. Prompt Engineering

# 6. OCI Generative AI Security

## 6.1 Core Principle
## 6.2 Dedicated AI Clusters
## 6.3 Integration with OCI Security Services

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||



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

An Embedding Model is a model (usually of encoder-only architecture) that converts text into vector numerical representations (embeddings), capturing the semantic meaning of that text—without generating new text as output.

- Entrada: texto (palavra, frase, parágrafo ou documento).
- Saída: um vetor numérico (não é texto!) — com dezenas, centenas ou milhares de dimensões.
- Não gera respostas — apenas representa o texto matematicamente.

### 2.3.1 Embedding Models Available in OCI Generative AI

Modelo | Dimensões | Limite de tokens
-- | -- | --
cohere.embed-english | 1.024 | 512
cohere.embed-english-lite | 384 (menor/mais rápido) | 512
cohere.embed-multilingual | 1.024 | 512
Cohere Embed v3 | 1.024 (v3-lite: 384) | 512

### 2.3.2 Numerical Similarity

Numerical similarity refers to how similar two vectors are to each other.

**Similarity metrics**

- Cosine Similarity

   - Measures how similar two vectors are through the angle between them.
   - It ignores the size (magnitude) of the vectors—only the direction matters.
   - The smaller the angle between two vectors, the more semantically similar they are.

- Dot Product Similarity

   - It measures a combination of direction AND magnitude between two vectors.
   - Unlike the cosine, the size of the vector matters here — "larger" vectors can generate higher similarity values, even if the direction is similar.

### 2.3.3 Clustering Example

One of the most powerful behaviors of embeddings is that, by converting text into numerical vectors that capture meaning, words and sentences with similar meanings naturally cluster together in the vector space—forming semantic clusters—even without any explicit instruction to do so. This principle applies to both individual words and entire sentences, allowing any type of text to be compared based on meaning, not on exact word matching.

- Sentence embeddings map entire sentences into vectors
- Similar sentences → similar vectors
- Different sentences → different vectors

### 2.3.4 Input Size Limits

When using the Embeddings API in OCI:

- Max 96 inputs per request
- Each input must be < 512 tokens
- You can embed:
   - Single sentences
   - Multiple paragraphs
   - Files with multiple lines

# 3. Training OCI

## 3.1 Train an LLM From Scratch

Training your own LLM completely from scratch — rather than using an existing pre-trained foundation model — is generally not recommended, even if you have your own domain-specific data. The material lays out three major reasons why this is impractical for most organizations.

- Extremely High Cost
   - Training a 10B parameter model costs around **$1M**
   - Requires massive datasets (e.g., LLaMA-2 trained on 2 trillion tokens ≈ 1 billion legal briefs)

-  Need for Huge Labeled/Annotated Datasets
   - Annotation requires categorized, tagged, and high-quality data
   - Very time-consuming and expensive

- Requires Deep Expertise
   - Must understand model performance, hardware failures, monitoring, and limitations
   - Pre-training is extremely complex





## 3.2 Three Ways to Customize LLMs

### 3.2.1 In-Context Learning (ICL) / Few-Shot Prompting

### 3.2.2 Fine-Tuning

Fine-tuning is the process of taking a pre-trained foundation model and providing additional training using your own customized dataset. By doing this, you adjust the model so that it learns:

- Your specific domain (e.g., legal, medical, financial).
- Your language/communication style.
- Your specific tasks (what you want the model to do well).

Fine-tuning is a much more viable alternative than training a model from scratch (remember the 3 reasons why training from scratch is not recommended?) — you take advantage of all the knowledge already embedded in the base model and simply refine/specialize that knowledge.

#### Fine-Tuning Workflow in OCI Generative AI

Preliminary Definition: Custom Model

A custom model is a fine-tuned version of a pre-trained foundation model, created using your own dataset.

Workflow Steps
- Create a Dedicated AI Cluster
   - Cluster type: Fine-tuning cluster (remember the unit types we saw before — Large Cohere, Small Cohere, Large Meta — all support fine-tuning, except Embed Cohere).
- Gather the training data
   - Typically annotated (input/output pairs).
   - Note: this step and step 1 can be swapped in order (not strictly sequential).
- Start the fine-tuning process
   - Providing the dataset + desired settings.
- Obtain the fine-tuned model
   - The final result is your custom model — ready for use (inference).

#### Fine-Tuning Techniques in OCI Generative AI

OCI supports two techniques:

- <u>Vanilla Fine-Tuning</u>
   - Updates all or most model weights
   - Requires:
       - Longer training time
       - Higher cost
       - More GPU resources

- <u>T-Few Fine-Tuning (Recommended)</u>

T-Few = Few-Shot Parameter Efficient Fine-Tuning (PEFT)

What T-Few Does:

Updates only a tiny fraction of the model's weights\
Inserts small additional layers\
These layers contain **~0.01%** of the baseline model size\
Only these new layers are updated during training

Advantages:

Much faster training\
Much cheaper\
Significantly less GPU usage\
Good performance with a small training dataset\
Still retains original model knowledge

### 3.2.3 Retrieval Augmented Generation (RAG)

# 4. Dedicated AI Clusters

## 4.1 Overview

Dedicated AI Clusters are GPU-based computing environments used specifically for two types of workloads: fine-tuning and inference—the two concepts we just detailed in the previous explanation.

- Key Features:
    - Dedicated GPUs: Each customer gets isolated GPU resources for their workloads.  
    - RDMA Cluster Networking:
         - Enables ultra-low latency communication between GPUs.  
         - Supports large-scale distributed training and inference.  
    - Security Isolation: 
         - GPU clusters are securely separated between customers.  
         - Ensures data privacy and workload protection.

- Benefits:
    - High performance for intensive AI training and inference.  
    - Scalable infrastructure without manual management.  
    - Suitable for enterprises with strict security or performance requirements.

## 4.2 Cluster Unit Types

OCI Generative AI provides four dedicated AI cluster unit types, each tied to specific model families.

### 4.2.1 Large Cohere Dedicated

- Supports fine-tuning and hosting
- Used only for Cohere Command R family
- Example supported models:
  - Command R+
  - Command R (various versions)






### 4.2.2 Small Cohere Dedicated

- Supports fine-tuning and hosting for Cohere Command R family
- Used for smaller Cohere models compared to the Large Cohere unit

### 4.2.3 Embed Cohere Dedicated

- Used only for hosting Cohere embedding models
- Fine-tuning is not supported (industry standard)
- Supported models:
  - Cohere English Embeddings (various sizes)
  - Cohere Multilingual Embeddings
  - Lite versions

### 4.2.4 Large Meta Dedicated

- Supports fine-tuning and hosting for Meta Llama models
- Supported models:
  - Llama 3.3
  - Llama 3.1 (70B)
  - Llama 3.2 Vision (11B and 90B)
  - Llama 3.1 (405B)

**Important Notes**

- Each unit type corresponds to a specific family — you cannot mix models across unit types
- Service limits for these units are zero by default
- To use them, you must request a service limit increase
- Example service limit names:
  - `dedicated-unit-large-cohere-count`
  - `dedicated-unit-small-cohere-count`
  - `dedicated-unit-embed-cohere-count`
  - `dedicated-unit-large-meta-count`

## 4.3 Cluster Sizing Requirements

Below is how many units each model type requires for fine-tuning and hosting.

## 3.1 Cohere Command R+ (08-2024)
- Fine-tuning: ❌ Not supported
- Hosting: 2 × Large Cohere Dedicated units

## 3.2 Cohere Command R (08-2024)
- Fine-tuning: 8 × Small Cohere units
- Hosting: 1 × Small Cohere unit

## 3.3 Meta Llama Models
- Llama 3.3, 3.1 (70B), 3.2 Vision, 3.1 (405B)
- Fine-tuning: 4 × Large Meta units
- Hosting: 1 × Large Meta unit

## 3.4 Cohere Embedding Models
- Fine-tuning: ❌ Not supported
- Hosting: 1 × Embed Cohere unit

## 4.4 Pricing Model

- Scenario:
Bob wants to:\
Fine-tune a Cohere Command R (08-2024) model\
Host the fine-tuned model for the entire month

### 4.4.1 Fine-tuning Calculations
- Requires: 8 Small Cohere units
- Duration: 5 hours
- Frequency: Once per week (4 times per month)

```yaml

Fine-tuning usage = 8 units × 5 hours × 4 weeks
= 160 unit-hours

```



### 4.4.2 Hosting Calculations
- Requires: 1 Small Cohere unit
- Duration: Entire month (744 hours)

```yaml

Hosting usage = 1 unit × 744 hours
= 744 unit-hours

```


### 4.4.3 Total Monthly Unit Usage

```yaml

160 (fine-tuning) + 744 (hosting) = 904 unit-hours

```


### 4.4.4 Cost Calculation
- Assuming:
Small Cohere Dedicated unit price: $6.50 per unit-hour

```yaml

Total monthly cost = 904 × $6.50
≈ $5,876

```



# 5. Prompt Engineering

# 6. OCI Generative AI Security

This lesson explains how OCI ensures security, data privacy, and isolation for Generative AI workloads. The architecture combines dedicated GPU clusters, network isolation, and OCI security services.

## 1. Security as a Core Design Principle

OCI Generative AI is built with security and privacy as foundational design pillars. The platform ensures that:

- Customer workloads remain isolated
- Models and data are never shared across customers
- Access to models is tightly controlled using OCI's identity and security services

## 2. Dedicated AI Clusters

OCI provides dedicated GPU clusters for each customer.

### 2.1 GPU Isolation
- GPUs assigned to a customer are not shared with others
- Ensures isolation of:
  - Base models
  - Fine-tuned models
  - Customer data

### 2.2 Dedicated RDMA Network
- Each customer's GPU pool operates in a dedicated RDMA network for:
  - Low-latency communication
  - High-performance distributed training
  - Secure isolation from other customers

## 3. Model and Data Isolation

Each customer receives a fully isolated AI environment.

### 3.1 Model Isolation

- Base model endpoints and fine-tuned model endpoints run only within the customer's AI cluster
- Custom models from Customer A cannot be accessed by Customer B

### 3.2 Data Access Isolation

- Customer data remains restricted to the customer's own tenancy
- Only the customer's applications can access:
  - Their own base models
  - Their own custom model endpoints

- Example Scenario:
   - Customer 1 runs models X and Y in their cluster
   - Customer 2 runs model Z in a separate cluster
   - Customer 2's application cannot access models X or Y
   - Strict separation ensures privacy and compliance

## 4. Integration with OCI Security Services

OCI Generative AI leverages core OCI security services to enforce additional protection layers.

### 4.1 OCI Identity and Access Management (IAM)

- Used for:
    - Authentication (who can call the models)
    - Authorization (what models each app/user can use)

Example:
Application X can access Custom Model X\
Application Y may only access a base model

- IAM controls:
   - Access policies
   - User permissions
   - Service principals

### 4.2 OCI Key Management

Used to securely store and manage keys for encryption.

- Key Uses:
   - Stores base model encryption keys
   - Ensures secure management and rotation of keys
   - All data is encrypted according to OCI's security standards

### 4.3 OCI Object Storage

- Used to store:
   - Fine-tuned model weights
   - Base model weights

- Security Characteristics:
   - All objects are encrypted by default
   - Encryption keys are managed through OCI Key Management
   - Ensures safe storage of sensitive model parameters



