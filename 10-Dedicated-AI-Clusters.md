# 1. Definition:

Dedicated AI Clusters are GPU-based compute environments used for fine-tuning and inference workloads.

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

---

# 2. Cluster Unit Types

OCI Generative AI provides four dedicated AI cluster unit types, each tied to specific model families.

## 2.1 Large Cohere Dedicated

- Supports fine-tuning and hosting
- Used only for Cohere Command R family
- Example supported models:
  - Command R+
  - Command R (various versions)

## 2.2 Small Cohere Dedicated

- Supports fine-tuning and hosting for Cohere Command R family
- Used for smaller Cohere models compared to the Large Cohere unit

## 2.3 Embed Cohere Dedicated

- Used only for hosting Cohere embedding models
- Fine-tuning is not supported (industry standard)
- Supported models:
  - Cohere English Embeddings (various sizes)
  - Cohere Multilingual Embeddings
  - Lite versions

## 2.4 Large Meta Dedicated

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

# 3. Cluster Sizing Requirements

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

# 4. Sizing Example

Goal:
Fine-tune and host a Cohere Command R (08-2024) custom model.

- Requirements:
    - Fine-tuning: 8 Small Cohere units
    - Hosting: 1 Small Cohere unit

- Total Service Limit Needed:

```yaml

dedicated-unit-small-cohere-count = 9

```

# 5. Pricing Model

OCI charges based on **unit-hour consumption**.

## 5.1 Commitment Rules
- Fine-tuning cluster:
  - Minimum charge: 1 hour
  - Billed per hour of actual fine-tuning time

- Hosting cluster:
  - Must run for the entire month
  - 1 month = 744 hours

## 5.2 Pricing Example

- Scenario:
Bob wants to:\
Fine-tune a Cohere Command R (08-2024) model\
Host the fine-tuned model for the entire month

## 5.2.1 Fine-tuning Calculations
- Requires: 8 Small Cohere units
- Duration: 5 hours
- Frequency: Once per week (4 times per month)

```yaml

Fine-tuning usage = 8 units × 5 hours × 4 weeks
= 160 unit-hours

```


## 5.2.2 Hosting Calculations
- Requires: 1 Small Cohere unit
- Duration: Entire month (744 hours)

```yaml

Hosting usage = 1 unit × 744 hours
= 744 unit-hours

```


## 5.2.3 Total Monthly Unit Usage

```yaml

160 (fine-tuning) + 744 (hosting) = 904 unit-hours

```


## 5.3 Cost Calculation
- Assuming:
Small Cohere Dedicated unit price: $6.50 per unit-hour

```yaml

Total monthly cost = 904 × $6.50
≈ $5,876

```
