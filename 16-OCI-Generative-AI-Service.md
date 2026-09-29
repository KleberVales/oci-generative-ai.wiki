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

- Introduction to AI Vector Search in Oracle Database 23ai.
- Components available in the database.
- How AI Vector Search powers Gen AI pipelines with your data and apps.
- Topics covered: Database-native vector generation, VECTOR datatype, VECTOR_DISTANCE function, Vector Search SQL, Vector Index syntax, similarity search over joins, and Gen AI pipelines.

## 2.2 Oracle AI Vector Search

Vector Search is a data retrieval technique that represents data items (text, images, audio, etc.) as high-dimensional numerical vectors called embeddings, and finds items most similar to a query by computing the distance between the query's vector and the stored vectors—enabling semantic, meaning-based search rather than exact keyword matching.

- **Built into Oracle Database 23ai**.
- **Converged database approach**: Supports JSON, XML, graph, spatial, text, relational, and vectors for data-driven workloads (unlike single-purpose vector databases).
- **Innovative technology**: Enhances information retrieval by enabling efficient searches based on semantics across structured and unstructured data.
- **Critical component** of modern Gen AI systems.
- **SQL support**:
  - Database-native vector generation.
  - VECTOR datatype for storing vector embeddings.
  - SQL syntax and functions to perform similarity search with ease.
  - Approximate search index packaged and tuned for high performance and quality.
- **Model integration**: Use models with API calls or load an ONNX model into the database (e.g., resnet_50).
- **Example**: Pass a model and query image into `VECTOR_EMBEDDING` function → returns a vector → similarity search returns top matches of images that look like the query image.

## 2.3 Database-Native Vector Embedding Generation

- **API calls**: Use models with API calls.
- **ONNX model**: Load an ONNX model directly into the database.
- **Example**: `resnet_50` loaded into the database.
- **Process**: Pass the model and query image into `VECTOR_EMBEDDING` function → function returns a vector.
- **Storage**: Database stores embeddings of other images.
- **Search**: Using the same `VECTOR_EMBEDDING` function and model, AI Vector Search performs similarity searches to return top matches.

## 2.4 Vector Datatype

- **VECTOR datatype** added to create tables with vector columns, even with relational data.
- **Dimension format**: Can be included or use a simpler VECTOR specification without the dimension format.
- **Why useful**: As models evolve and newer machine learning embedding models become available, your schema can stay the same.

## 2.5 Vector Distance Function

Definition

Vector Distance Function is a mathematical function that quantifies the dissimilarity between two vectors by computing a distance score based on a chosen metric (such as cosine, Euclidean, or dot product), where a smaller score indicates greater similarity—used in AI Vector Search to rank and retrieve the most semantically similar items to a query.

### Why It Matters
When you perform a similarity search, the database needs a way to rank stored vectors against your query vector. The distance function provides that ranking mechanism. It is the computational heart of vector search—without it, the database cannot determine which results are "closest" to your query.

### How It Works (Step by Step)

1. **Two Vectors Are Compared**
   - A **query vector** (generated from your search input, e.g., a text prompt or image).
   - A **stored vector** (an embedding already saved in the database).

2. **A Distance Metric Is Applied**
   The function calculates a numerical score representing how far apart the two vectors are.

3. **Results Are Ranked**
   Vectors with the smallest distance are considered the most similar and are returned first.

4. **Top-K Retrieval**
   The database returns the K nearest neighbors (e.g., top 5, top 10) based on the distance scores.

### Common Distance Metrics

| Metric | Description | When to Use |
|---|---|---|
| **Cosine** (default) | Measures the angle between two vectors; ignores magnitude. Ranges from -1 to 1 (or 0 to 1 for normalized vectors). | Most common for text embeddings; works well when direction matters more than length. |
| **Euclidean (L2)** | Measures the straight-line distance between two points. | Good for image embeddings and when magnitude matters. |
| **Dot Product** | Measures the projection of one vector onto another. | Often used when vectors are normalized; fast to compute. |
| **Manhattan (L1)** | Sum of absolute differences along each dimension. | Less common; useful for certain sparse data. |

### Choosing the Right Metric

The distance metric should be chosen based on **the model that generated the embeddings**. Different embedding models are trained with different objectives, and using the wrong distance metric can produce poor search results. For example:
- Cohere embedding models typically work best with **cosine** distance.
- Some image models (like resnet) may work better with **Euclidean** distance.

### Syntax in Oracle Database 23ai

```sql
VECTOR_DISTANCE(vector1, vector2, [distance_metric])
```
- `vector1`, `vector2`: The two vectors to compare.
- `distance_metric`: Optional; defaults to `COSINE`. Can be `EUCLIDEAN`, `DOT`, `MANHATTAN`, etc.

### Example

```sql
SELECT customer_id, VECTOR_DISTANCE(customer_embedding, :query_vec, COSINE) AS distance
FROM customers
ORDER BY distance
FETCH APPROXIMATE FIRST 5 ROWS ONLY;
```
This returns the top 5 customers whose embeddings are most similar to the query vector, ranked by cosine distance.

- **VECTOR_DISTANCE function**: Used to determine the distance between vectors.
- **Similarity**: The smaller the distance between vectors, the more similar the entities.
- **Distance metric**: Can be stated to change from the default cosine.
- **Choice**: Should be chosen based on the model used to generate the vector embeddings.

## 2.6 Vector Search SQL

- **Usage**: Vector Search is used in SQL statements to find the closest matches to a given query.
- **Example**: Find the top 10 positions matching a candidate's resume in their preferred cities.
- **Integration**: Combines applicant data, job data, and AI Vector Search in five lines of SQL.
- **Benefits**: Single integrated solution, all data fully consistent, simple to implement.

## 2.7 Vector Index Syntax

- **Purpose**: Vector Indexes are not just for performance but can also control accuracy.
- **Creation**: Same as creating an index on other tables.
- **Additional options**: Organization and distance.
- **Organization**:
  - `INMEMORY NEIGHBOR GRAPH`: For in-memory indexes.
  - `NEIGHBOR PARTITIONS`: Otherwise.
- **DISTANCE clause**: Optional with default of COSINE; should be based on the model used to generate embeddings.
- **TARGET ACCURACY clause**: Indicates the default accuracy the index should use for similarity search queries.
- **Query-level accuracy**: Can also specify target accuracy in a query and the indexes used with approximate searches.
- **APPROXIMATE keyword**: Specify in the FETCH clause to indicate a similarity search using a Vector Index.
- **Example**: Returning top five customers; accuracy (defined in index or query) provides quality of approximate results.
  - Target accuracy of 80 → top five has four out of five correct matches (80% accuracy).
- **Exact search**: If no Vector Index with the query, an exact search might be used, or the SQL Optimizer might decide an index access plan is too expensive and uses exact.

## 2.8 Similarity Search Over Joins

- **Differentiator**: Similarity search over joins is a differentiator with Oracle Database 23ai.
- **Why essential**: Enterprise data is usually normalized and available to provide more data attributes.
- **Optimizer**: Cost-based optimizer decides on the join choice and the vector index used for query performance.
- **Example**: Query joins three tables—Author, Books, and Pages.
  - Each page in the Pages table has an individual embedding stored in the vector column.
  - `qVec` is a text embedding being searched on the pages.
  - Query returns the top five books containing text similar to the query text, where the genre is fiction and the author comes from India.

## 2.9 AI Vector Search powers Gen AI pipelines

- **Gen AI pipeline**: AI Vector Search can power a Gen AI pipeline.
- **Data sources**: Can be anything—a database, a CSV file, even a social media handle.
- **Document loader**: Used to bring documents in.
- **Transformation**: Summarize, split, generate vectors using an embedding model stored in the vector database.
- **Usage**: Users can do similarity searches or use a RAG design pattern to interact with LLMs.
- **Full processing**: Oracle Database 23ai and AI Vector Search allow you to fully process the Gen AI pipeline.
- **Third-party frameworks**: Tight integration with LangChain and LlamaIndex to enable developers to build more sophisticated applications.
- **Integration**: Seamlessly integrated with Oracle Database 23ai for enterprise-grade performance and reliability.
- **Converged SQL processing**: Perform AI vector power similarity searches directly on business data.
- **Single query**: Combine relational, document, spatial, graph, machine learning, and AI Vector Search.
- **Orchestration**: Efficient orchestration of Gen AI pipelines natively in the database or through integrated third-party frameworks.

# 3. Select AI

## 3.1 Natural Language Queries Just Ask Your Database
## 3.2 Agenda
## 3.3 Autonomous Database Select AI
## 3.4 Select AI
## 3.5 Select AI Translates your language into Oracle SQL Language
## 3.6 Easy to Extend and build new natural language Apps
## 3.7 Have a conversation to get your questions answered
## 3.8 SQL Query Generation process flow

