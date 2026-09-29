# 1. OCI Generative AI

## 1.1 OCI Generative AI Service
## 1.2 How does OCI Generative AI Service work?
## 1.3 Pretrained Foundational Models
## 1.4 Fine-tuning
## 1.5 Dedicated AI Clusters

# 2. Vector Search

## 2.1 Agenda
## 2.2 Oracle AI Vector Search
## 2.3 Database-Native Vector Embedding Generation
## 2.4 Vector Datatype
## 2.5 VEctor Distance Function
## 2.6 Vector Search SQL
## 2.7 Vector Index Syntax
## 2.8 Similarity Search Over Joins
## 2.9 AI Vector Search powers Gen AI pipelines

# 3. Select AI

## 3.1 Natural Language Queries Just Ask Your Database
## 3.2 Agenda
## 3.3 Autonomous Database Select AI
## 3.4 Select AI
## 3.5 Select AI Translates your language into Oracle SQL Language
## 3.6 Easy to Extend and build new natural language Apps
## 3.7 Have a conversation to get your questions answered
## 3.8 SQL Query Generation process flow

---

.\
.\
.\
.

---

# 1. OCI Generative AI

## 1.1 OCI Generative AI Service

- **Fully managed service** that provides a set of customizable large language models (LLMs).
- **Single API access**: Flexibility to use different foundational models with minimal code changes.
- **Serverless**: No infrastructure to manage.
- **Three key characteristics**:
  1. Choice of pre-trained foundational models from Meta and Cohere.
  2. Flexible fine-tuning to create custom models with your own data.
  3. Dedicated AI clusters (GPU-based compute resources for fine-tuning and inference).

## 1.2 How does OCI Generative AI Service work?

- **Input/Output**: You provide text input as a prompt and get a response.
- **Natural language**: Ask questions in natural language and optionally submit text (documents, emails, product reviews, etc.).
- **Reasoning**: The service reasons over the text and provides intelligent answers.
- **Scale**: Built to understand, generate, and process human language at a massive scale.
- **Use cases**:
  - Chat and dialogue
  - Text generation
  - Information retrieval
  - Semantic search

## 1.3 Pretrained Foundational Models

Two classes of pre-trained foundational models:

**Chat Models**
- **Models**: command-r-plus, command-r-16k, Llama 3-70B-Instruct.
- **Cohere family (command-r vs. command-r-plus)**:
  - command-r-plus: More powerful, handles larger requests, more expensive. User prompt up to **128,000 tokens**.
  - command-r: Entry-level use cases, more affordable. Limited to **16,000 tokens**.
- **Conversational**: Chat models keep context of previous prompts for follow-up questions.
- **Instruction-tuned**: Base models undergo additional training (instruction tuning) to better follow human language instructions (e.g., generate an email, summarize text).

**Embedding Models**
- **Models**: Embed English, Embed Multilingual.
- **Embeddings**: Text converted to a vector of numbers; makes it easy for computers to understand relationships between pieces of text.
- **Primary use**: Semantic search (search based on meaning rather than keywords/lexical search).
- **Multilingual**: Supports 100+ languages; can search within a language (e.g., French query on French documents) or across languages (e.g., Chinese query on French documents).

## 1.4 Fine-tuning

- **Definition**: Optimizing a pre-trained foundational model on a smaller, domain-specific data set.
- **Process**: Pre-trained model + custom data → custom model.
- **Two main benefits**:
  1. Improves model performance on specific domains and tasks.
  2. Improves model efficiency.
- **When to use**: When a pre-trained model doesn't perform your task well, or you want to teach it something new.
- **T-few fine-tuning**:
  - Enables fast and efficient customization.
  - Inserts new layers in the base model and selectively updates only a fraction of the model's weights.
  - Reduces overall training time and cost compared to vanilla fine-tuning (which updates all or most layers).

## 1.5 Dedicated AI Clusters

- **Definition**: GPU-based compute resources that host customers' fine-tuning and inference workloads.
- **Components**:
  - Dedicated GPUs (GPU pool).
  - Exclusive RDMA cluster networking for connecting GPUs.
- **RDMA networking**: Allows creation of large clusters of GPU instances with ultra-low latency networking.
- **Security**: GPUs allocated for a customer's Gen AI task are isolated from other GPUs.

# 2. Vector Search

## 2.1 Agenda
## 2.2 Oracle AI Vector Search
## 2.3 Database-Native Vector Embedding Generation
## 2.4 Vector Datatype
## 2.5 VEctor Distance Function
## 2.6 Vector Search SQL
## 2.7 Vector Index Syntax
## 2.8 Similarity Search Over Joins
## 2.9 AI Vector Search powers Gen AI pipelines

# 3. Select AI

## 3.1 Natural Language Queries Just Ask Your Database
## 3.2 Agenda
## 3.3 Autonomous Database Select AI
## 3.4 Select AI
## 3.5 Select AI Translates your language into Oracle SQL Language
## 3.6 Easy to Extend and build new natural language Apps
## 3.7 Have a conversation to get your questions answered
## 3.8 SQL Query Generation process flow

