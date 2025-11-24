# 1. Should You Train an LLM From Scratch?

Training an LLM from scratch with your own data is **not recommended**, for three major reasons:

## 1.1 Extremely High Cost
- Training a 10B parameter model costs around **$1M**
- Requires massive datasets (e.g., LLaMA-2 trained on 2 trillion tokens ≈ 1 billion legal briefs)

## 1.2 Need for Huge Labeled/Annotated Datasets
- Annotation requires categorized, tagged, and high-quality data
- Very time-consuming and expensive

## 1.3 Requires Deep Expertise
- Must understand model performance, hardware failures, monitoring, and limitations
- Pre-training is extremely complex

# 2. Three Ways to Customize LLMs

Instead of training from scratch, there are three practical techniques to customize LLMs with your data:

## 2.1 In-Context Learning (ICL) / Few-Shot Prompting

**What it is:**
- You include examples within the prompt to teach the model how to perform a task

**Examples:**
- Translation examples
- Demonstrations of classification
- Input/output pairs for style or formatting

**Limitations:**
- Context window length (many models: ~4k tokens)
- Latency increases because prompts become longer
- Does not modify the model — only conditions it temporarily

# 2.2 Fine-Tuning

- **Fine-tuning** = Taking a pre-trained foundational model and providing additional training using your own custom dataset
- You adjust the model so it learns:
  - Your specific domain
  - Your style
  - Your tasks

**What it is:**
- Optimizing a pre-trained model on a smaller, domain-specific dataset

**When to Use:**
- The pre-trained LLM performs poorly on your task
- You need the model to learn something new
- Your prompt is too long and hits the context window limit
- You need a specific formatting, tone, or style consistently

## 2. Fine-Tuning Workflow in OCI Generative AI

### Before the workflow:
**Definition — Custom Model**
- A custom model is a fine-tuned version of a pre-trained foundational model using your dataset

### Workflow Steps
1. **Create a dedicated AI cluster**
   - Cluster type: Fine-tuning cluster
2. **Gather training data**
   - Typically annotated (input/output pairs)
   - This step and step 1 can be swapped
3. **Start the fine-tuning process**
   - Provide dataset + configurations
4. **Obtain the fine-tuned model**
   - The output is your custom model
   - This will later be shown in the OCI Console demo

## 5. Fine-Tuning Techniques in OCI Generative AI

OCI supports two techniques:

### 5.1 Vanilla Fine-Tuning
- Updates all or most model weights
- Requires:
  - Longer training time
  - Higher cost
  - More GPU resources

### 5.2 T-Few Fine-Tuning (Recommended)
- **T-Few** = Few-Shot Parameter Efficient Fine-Tuning (PEFT)

**What T-Few Does:**
- Updates only a tiny fraction of the model's weights
- Inserts small additional layers
- These layers contain **~0.01%** of the baseline model size
- Only these new layers are updated during training

**Advantages:**
- Much faster training
- Much cheaper
- Significantly less GPU usage
- Good performance with a small training dataset
- Still retains original model knowledge

## 6. How T-Few Fine-Tuning Works (Simplified)

**Start with:**
- Base model weights
- Annotated dataset (input/output pairs)

**Process:**
1. Generate a supplementary set of fine-tuned weights
   - Very small (0.01% of base model)
2. Apply these weights to specific T-Few transformer layers
   - Instead of updating all layers
3. Model learns the new task while retaining its general knowledge

**Result:** A fast, low-cost fine-tuning solution.



## 2.3 Retrieval Augmented Generation (RAG)

**What it is:**
- Connecting the LLM to an external knowledge base (DB, wiki, vector store) so it can use private or frequently updated data

**What "grounded responses" means:**
- Output is supported by retrieved documents
- Reduces hallucination
- Ensures answers reflect the latest enterprise data

**Example Use Case:**
- **User:** "Can I return the dress I purchased?"
- **The chatbot:**
  - Retrieves the return policy
  - Retrieves purchase details
  - Determines if the item was on sale

**Advantages:**
- Always uses latest data
- No fine-tuning required
- Reduces hallucinations by grounding responses

**Disadvantages:**
- More complex architecture
- Requires compatible data sources
- Requires embedding + vector retrieval pipeline

# 3. Comparing the Three Techniques

| Technique | When to Use | Advantages | Disadvantages |
|-----------|-------------|------------|---------------|
| **Few-Shot Prompting** | Model already understands the topic | Simple, zero cost | Adds latency; limited by context window |
| **Fine-Tuning** | Model fails at task; need new skills or style | High performance, efficient, no latency impact | Requires labeled data; labor intensive |
| **RAG** | Data changes often; need enterprise grounding | Latest data, no fine-tuning, reduces hallucination | Complex setup; requires data sources + vector DB |

# 4. How to Choose Which Technique to Use

Think in terms of two axes:

- **Horizontal Axis — Context Optimization**
  - Does the model need external knowledge?
  - If yes → **RAG**

- **Vertical Axis — LLM Optimization**
  - Does the model need to behave differently or learn new tasks?
  - If yes → **Fine-Tuning**

## Start Simple
The recommended process:

1. **Start with prompt engineering**
   - Create baseline evaluation
   - Add few-shot examples
   - Improve performance

2. **Add simple retriever (RAG)**
   - Give model access to enterprise data

3. **If formatting/tone is not ideal → Fine-tune**
   - Optimize retrieval if needed

**Most real applications combine all three techniques.**

# 5. Typical Customization Journey

1. Start with a prompt
2. Build an evaluation framework
3. Add few-shot examples
4. Implement RAG to include enterprise data
5. Fine-tune for style, tone, or structured output
6. Optimize RAG + fine-tuning iteratively

This results in a robust system that:
- Uses enterprise data
- Follows preferred style
- Reduces hallucinations
- Performs consistently

# 6. Summary

- Training LLMs from scratch is **expensive and complex**
- Use three practical methods to customize models:
  1. Few-shot prompting
  2. Fine-tuning
  3. RAG

- Each technique solves different problems:
  - **Prompting** → simple teaching
  - **Fine-tuning** → model learns new behavior
  - **RAG** → model accesses private or updated data

- **In real systems, all techniques are often used together**


# Inference 

## Inference
- **Traditional ML:** Inference = using a trained model to make predictions
- **LLMs:** Inference = model receives new text input → generates text output based on what it learned during pre-training + fine-tuning

## 3. Inference Workflow in OCI Generative AI

### Definition — Model Endpoint
A Model Endpoint is a specific interface on the dedicated AI cluster that:
- Receives user requests
- Returns the generated text responses

### Workflow Steps
1. **Create a dedicated AI cluster**
   - Cluster type: Hosting cluster
2. **Create the model endpoint**
   - Connects the cluster to applications
3. **Serve traffic / production load**
   - Endpoint receives input and returns model output

## 7. Reducing Inference Cost with T-Few

**Inference** = expensive because GPU must load model weights.

OCI reduces cost using:

### Multi-tenancy on Hosting Clusters
- One hosting cluster can serve:
  - 1 base model endpoint
  - N custom (fine-tuned) model endpoints
- All can serve requests concurrently
- They share GPU resources

### Why this is cheaper
- Fine-tuned models differ minimally from the base model
- Only a small set of weights is different
- The shared (common) weights are loaded once into GPU memory
- Each fine-tuned variation loads only the tiny additional weights

### GPU Memory Optimization
- **Traditional GPU constraints:** switching models is expensive
- **In OCI:**
  - Base model is loaded once
  - Custom models reuse most weights
  - Only T-Few delta parameters are swapped
- **Result:** minimal overhead, efficient memory usage

### Endpoints
- Can be deactivated to stop serving requests
- Can be reactivated later with no full reload cost

## 8. Summary of the Lesson

- **Fine-tuning** = adjusting a foundational model using your dataset
- **Inference** = generating output from a trained model
- **OCI uses dedicated AI clusters** for consistent performance
- **Two cluster types:** fine-tuning and hosting
- **OCI supports Vanilla and T-Few fine-tuning**
- **T-Few is:**
  - Faster
  - Cheaper
  - More efficient
  - Ideal for most enterprise tasks
- **OCI reduces inference cost through:**
  - Multi-tenancy
  - Parameter sharing
  - Minimal GPU switching overhead