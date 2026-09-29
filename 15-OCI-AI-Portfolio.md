# 1. AI Services Overview

## 1.1 AI for the enterprise
## 1.2 Oracle AI Stack
## 1.3 Ways to access Oracle Cloud Infrastructure AI Services
## 1.4 Overview of AI Services
## 1.5 Language Overview
## 1.6 Vision
## 1.7 Speech
## 1.8 Document Understanding
## 1.9 Digital Assistant

# 2. ML Services Overview

## 2.1 The Oracle AI Stack
## 2.2 What is Oracle Cloud Infrastructure Data Science?
## 2.3 Core Principles of OCI Data Science
## 2.4 What, Whom, Where, and How of Data Science
## 2.5 Data Science Features and Terminology

# 3. AI Infrastructure

## 3.1 What is a GPU?
## 3.2 NVIDIA GPU Comparison
## 3.3 OCI AI Infrastructure
## 3.4 OCI Supercluster with Nvidia Blackwell and Hopper GPUs
## 3.5 GPU Use Case

# 4. GPUs and Superclusters in OCI

# 5. Responsible AI

## 5.1 Trustworthy AI
## 5.2 What are guiding principles for AI to be trustworthy
## 5.3 AI Needs to Be Lawful
## 5.4 Human Ethics and Fundamental Rights
## 5.5 Ethical Principles and Requirements of Responsible AI
## 5.6 Responsible AI Cycle and Roles

---

.\
.\
.\
.

---

# 1. AI Services Overview

## 1.1 AI for the enterprise

- **Oracle's focus**: Bringing AI to the enterprise at every layer of the stack.
- **Foundation**: It all begins with **data and infrastructure layers**.
- **Flow**: OCI AI services consume data → AI services are consumed by applications.
- **Investment**: Extensive investment from infrastructure to SaaS applications.
- **Generative AI**: Massive scale models are the more recent steps.
- **Oracle AI**: The portfolio of cloud services for helping organizations use their data for business-specific uses.
- **Consumption model**: Business applications consume AI and ML services; the foundation of AI and ML services is data.
- **AI services**: Contain prebuilt models for specific uses; some are pretrained, some can be additionally trained by the customer with their own data.
- **API model**: Consumed by calling the API for the service, passing in the data to be processed, and the service returns a result.
- **No infrastructure**: No infrastructure to be managed for using AI services.


<img width="1097" height="603" alt="Screenshot from 2026-09-21 08-02-42" src="https://github.com/user-attachments/assets/bb41feca-b9cb-43a6-8932-6a368d7bc0b5" />

## 1.2 Oracle AI Stack

- **Layered approach**:
  - **Data and Infrastructure**: The foundation.
  - **AI Services**: Consume data; provide prebuilt models.
  - **Applications**: Consume AI services.
- **Scope**: From infrastructure to SaaS applications.
- **Recent additions**: Generative AI and massive scale models.
- **Purpose**: Help organizations use the data they have for business-specific uses.
- **Key principle**: AI services are built on data; applications are built on AI services.

<img width="1099" height="835" alt="Screenshot from 2026-09-21 08-03-14" src="https://github.com/user-attachments/assets/e06d00ee-7866-44b0-9426-60a9c7f81a1f" />

## 1.3 Ways to access Oracle Cloud Infrastructure AI Services

OCI AI services provide multiple methods for access:

| Method | Description |
|---|---|
| **OCI Console** | Easy-to-use, browser-based interface. Enables access to notebook sessions and all features of data science and AI services. Most common method. |
| **REST API** | Provides access to service functionality but requires programming expertise. API reference is provided in product documentation. |
| **Language SDK** | Programming language SDKs for Java, Python, TypeScript/JavaScript, .NET, Go, and Ruby. |
| **Command Line Interface (CLI)** | Provides both quick access and full functionality without the need for scripting. |

<img width="1099" height="835" alt="Screenshot from 2026-09-21 08-03-43" src="https://github.com/user-attachments/assets/96051ca3-442e-4c9e-adb4-806f72c74fda" />

## 1.4 Overview of AI Services

- **Definition**: A collection of services with prebuilt machine learning models that make it easier for developers to build a variety of business applications.
- **Custom training**: Models can also be custom trained for more accurate business results.
- **Services included**:
  1. **Digital Assistant**
  2. **Language**
  3. **Vision**
  4. **Speech**
  5. **Document Understanding**

<img width="1094" height="855" alt="Screenshot from 2026-09-21 08-04-07" src="https://github.com/user-attachments/assets/e451c04c-e027-498d-a852-ebe21e7660a3" />

## 1.5 Language Overview

- **Purpose**: Perform sophisticated text analysis at scale.
- **Approach**: Use pretrained and custom models to process unstructured text and extract insights without data science expertise.
- **Service components**:
  - **Pretrained models**:
    - Language detection
    - Sentiment analysis
    - Key phrase extraction
    - Text classification
    - Named entity recognition (NER)
    - Personal identifiable information (PII) detection
  - **Custom models**:
    - Named entity recognition
    - Text classification
    - Trained with domain-specific data sets
  - **Text translation**:
    - Neural machine translation
    - Translates text across numerous languages
- **OCR Language**: Allows sophisticated text analysis at scale.

<img width="1096" height="635" alt="Screenshot from 2026-09-21 08-04-31" src="https://github.com/user-attachments/assets/8f8ed2bc-b0c7-4a0c-b93d-1c0b0dc377a5" />

## 1.6 Vision

- **Purpose**: Upload images to detect and classify objects in them.
- **Model types**: Pretrained models and custom models are supported.
- **Image Analysis (pretrained models)**:
  - Object detection
  - Image classification
  - Optical character recognition (OCR)
- **Image Analysis (custom models)**:
  - **Custom object detection**: Detects the location of custom objects in an image and provides a bounding box.
  - **Custom image classification**: Builds a model to identify objects and scene-based features in an image.

<img width="1091" height="599" alt="Screenshot from 2026-09-21 08-04-56" src="https://github.com/user-attachments/assets/b5afb300-8a38-4f22-b1eb-0b3eebecfa62" />

## 1.7 Speech

- **Purpose**: Convert media files to readable text.
- **Output formats**: JSON and SRT format.
- **Capability**: Easily convert media files containing human speech into highly exact text transcriptions.

<img width="904" height="751" alt="Screenshot from 2026-09-21 08-05-19" src="https://github.com/user-attachments/assets/90512a60-62d7-4a61-888a-02b62f4cf057" />

## 1.8 Document Understanding

- **Purpose**: Upload documents to detect and classify text and objects in them.
- **Processing**: Process individual files or batches of documents.
- **Capabilities**:
  - **OCR**: Detect and recognize text in a document.
  - **Text Extraction**: Provides word-level and line-level text and the bounding box coordinates of where the text is found.
  - **Key Value Extraction**: Extracts a predefined list of key-value pairs of information from receipts, invoices, passports, and driver IDs.
  - **Table Extraction**: Extracts content in tabular format, maintaining the row and column relationship of cells.
  - **Document Classification**: Classifies documents into different types.

<img width="1047" height="693" alt="Screenshot from 2026-09-21 08-05-54" src="https://github.com/user-attachments/assets/a73e98a2-1b48-466b-8b31-2ccc997e500e" />

## 1.9 Digital Assistant

- **Definition**: A platform that allows you to create and deploy digital assistants—AI-driven interfaces that help users accomplish a variety of tasks with natural language conversations.
- **How it works**:
  - When a user engages with the Digital Assistant, it evaluates the user input and routes the conversation to and from the appropriate skills.
- **Capabilities**:
  - Greets the user upon access.
  - Upon user request, lists what it can do and provides entry points into the given skills.
  - Routes explicit user requests to the appropriate skills.
  - Handles interruptions to flows and disambiguation.
  - Handles requests to exit the bot.
- **Purpose**: Help users accomplish tasks through natural language conversations.

<img width="1058" height="700" alt="Screenshot from 2026-09-21 08-06-24" src="https://github.com/user-attachments/assets/6bfbc948-57fe-44b7-94e4-ca692a10e52e" />

# 2. ML Services Overview

## 2.1 The Oracle AI Stack

- **Oracle's focus**: Bringing AI to the enterprise at every layer of the stack.
- **Foundation**: It all begins with **data and infrastructure layers**.
- **Flow**: OCI AI services consume data → AI services are consumed by applications.
- **Investment**: Extensive investment from infrastructure to SaaS applications.
- **Recent additions**: Generative AI and massive scale models.
- **Oracle AI**: The portfolio of cloud services for helping organizations use their data for business-specific uses.
- **Consumption model**:
  - Business applications consume AI and ML services.
  - The foundation of AI and ML services is data.
- **AI services**:
  - Contain prebuilt models for specific uses.
  - Some are pretrained; some can be additionally trained by the customer with their own data.
  - Consumed by calling the API, passing in data to be processed; the service returns a result.
  - No infrastructure to be managed.
- **Layers** (from bottom to top):
  1. **Data and Infrastructure** — The foundation.
  2. **AI and ML Services** — Consume data; provide prebuilt models.
  3. **Applications** — Consume AI and ML services.
- **Scope**: From infrastructure to SaaS applications.

<img width="1079" height="843" alt="Screenshot from 2026-09-21 08-07-16" src="https://github.com/user-attachments/assets/8a1a4429-3efe-4600-b290-f2d3c303a691" />

## 2.2 What is Oracle Cloud Infrastructure Data Science?

- **Definition**: A fully managed, serverless platform for data science teams to build, train, and manage machine learning models in Oracle Cloud Infrastructure.
- **Purpose**: Enables data scientists and developers to build, train, deploy, and manage ML models at scale.
- **Role in the AI Stack**: Part of the AI and ML services layer that consumes data and is consumed by applications.
- **Integration**: Works with OCI AI services (Language, Vision, Speech, Document Understanding, Digital Assistant) and other OCI services.
- **Key characteristic**: Serverless — no infrastructure to manage.

<img width="1085" height="887" alt="Screenshot from 2026-09-21 08-07-45" src="https://github.com/user-attachments/assets/e6370fc1-084b-4e5b-afa8-2e560c1d27f0" />

## 2.3 Core Principles of OCI Data Science

- **Fully managed**: No infrastructure to manage; serverless.
- **End-to-end**: Covers the complete ML lifecycle — data exploration, model building, training, deployment, and management.
- **Collaborative**: Designed for data science teams to work together.
- **Open source friendly**: Supports popular open-source frameworks and tools (e.g., Python, Jupyter, scikit-learn, TensorFlow, PyTorch).
- **Scalable**: Built on OCI's enterprise-grade infrastructure.
- **Integrated**: Seamlessly works with other OCI services, including AI services, data lake, and autonomous database.
- **Secure**: Enterprise-grade security and governance.
- **Reproducible**: Supports versioning and reproducibility of experiments.

<img width="1076" height="839" alt="Screenshot from 2026-09-21 08-08-06" src="https://github.com/user-attachments/assets/92cea1c0-69e9-4505-895b-f994a5e4a5a3" />

## 2.4 What, Whom, Where, and How of Data Science

| Question | Answer |
|---|---|
| **What** | A fully managed, serverless platform for building, training, deploying, and managing machine learning models. |
| **Whom** | Data scientists, ML engineers, developers, and data analysts. |
| **Where** | In Oracle Cloud Infrastructure (OCI), accessible via the OCI Console, REST API, Language SDKs (Java, Python, TypeScript/JavaScript, .NET, Go, Ruby), and CLI. |
| **How** | Use notebook sessions, prebuilt models, custom training with your own data, and integration with other OCI services. No infrastructure to manage. |

<img width="1099" height="909" alt="Screenshot from 2026-09-21 08-08-34" src="https://github.com/user-attachments/assets/8e519020-350f-47b8-8b73-fd09afeaee92" />

## 2.5 Data Science Features and Terminology

- **Notebook Sessions**: Browser-based, interactive environments for data exploration, model building, and experimentation.
- **Prebuilt Models**: Ready-to-use models for common tasks (e.g., language detection, sentiment analysis, object detection).
- **Custom Models**: Models trained by the customer with their own domain-specific data sets for more accurate business results.
- **Model Training**: The process of teaching a model using data.
- **Model Deployment**: Making a trained model available for inference (predictions).
- **Inference**: The process of passing data to a model and getting a result.
- **API Access**: Consume AI/ML services by calling the API, passing in data, and receiving a result.
- **Access Methods**:
  - **OCI Console**: Browser-based interface; most common method.
  - **REST API**: Requires programming expertise; API reference in documentation.
  - **Language SDKs**: Java, Python, TypeScript/JavaScript, .NET, Go, Ruby.
  - **CLI**: Quick access and full functionality without scripting.
- **Serverless**: No infrastructure to manage.
- **AI Services** (consumable from Data Science):
  - **Language**: Text analysis at scale (pretrained and custom models, text translation).
  - **Vision**: Image analysis (object detection, image classification, OCR; custom models for custom object detection and classification).
  - **Speech**: Convert media files to readable text (JSON and SRT formats).
  - **Document Understanding**: Detect and classify text and objects in documents (OCR, text extraction, key-value extraction, table extraction, document classification).
  - **Digital Assistant**: Create and deploy AI-driven digital assistants for natural language conversations.
- **Generative AI**: Massive scale models; more recent addition to the stack.
- **Data Foundation**: The foundation of AI and ML services is data.

<img width="1114" height="770" alt="Screenshot from 2026-09-21 08-09-12" src="https://github.com/user-attachments/assets/05ea67e0-afd5-48f3-bff7-a2efaac1e4be" />

# 3. AI Infrastructure

## 3.1 What is a GPU?

- **Definition**: Graphics Processing Unit (GPU) — a very important component of AI infrastructure.
- **Why needed**: Machine learning and AI workloads need lots of repetitive calculations on huge amounts of data, especially for model training and inference.
- **What it is**: A piece of hardware incredibly good at certain types of calculations.
- **Parallel computing**: Designed to run many processes at the same time.
- **Architecture**: Thousands of lightweight cores, all working on their share of data in parallel.
- **Benefit**: Ability to crunch through extremely large data sets at tremendous speed.
- **Throughput**: Can process many inference tasks in parallel, leading to significantly higher throughput compared to CPU.
- **Use case**: Especially useful for batch processing or serving multiple requests simultaneously.
- **Framework optimization**: Modern GPUs are optimized for deep learning frameworks like TensorFlow, PyTorch, and ONNX Runtime.
- **Libraries**: These frameworks leverage GPU-specific libraries to accelerate computations.

<img width="1123" height="853" alt="Screenshot from 2026-09-21 08-09-41" src="https://github.com/user-attachments/assets/10e1e41d-7fb1-4324-bd64-b159c34b190f" />

## 3.2 NVIDIA GPU Comparison

| GPU | Year | Architecture | Key Features |
|---|---|---|---|
| **A100** | 2020 | Ampere | Tensor cores perform multiple fused multiply-accumulate operations in a single clock cycle; accelerates deep learning workloads. |
| **H100** | 2022 | Hopper | Dedicated transformer engine designed to optimize performance of transformer models. |
| **H200** | 2024 | Hopper | Like H100 but with more memory. |
| **Blackwell** | 2025 | Blackwell | Designed to accelerate large-scale AI models; aligns with growing focus on LLMs. |
| **Grace CPU** | — | — | Breakthrough processor designed for modern data centers running AI, Cloud, and HPC applications. |
| **GB200 (Grace Blackwell)** | 2025 | Blackwell | Superchip unlocks performance through four Blackwell GPUs unified with two base CPUs. |
| **L4** | — | — | GPU for a wide range of small, medium, and large use cases. |

<img width="1115" height="712" alt="Screenshot from 2026-09-21 08-10-08" src="https://github.com/user-attachments/assets/3000f37d-fcfc-49f8-802f-463f9c1da81d" />

## 3.3 OCI AI Infrastructure

- **Broadening lineup**: OCI is broadening its lineup of GPU compute to support a wide range of small, medium, and large use cases.
- **Generally available**: OCI Compute with 10,800 H100N and L40 GPU is now generally available.
- **Taking orders**: OCI Compute with H200, B200 GPUs, and GB200 superchips — generally available in 2025.
- **Superclusters**: Taking orders for superclusters built using these GPUs.
- **Performance gains**:
  - Beginning with H200: 4X performance of H100 superclusters.
  - With B200 and GB200: APEX performance of H100 for AI workloads.
- **Access**: OCI AI infrastructure can be used through OCI Data Science for training and deployment of LLMs.
- **AI Quick Actions**:
  - Directly deploy popular LLMs to VM or bare metal instances powered by GPU through OCI Data Science AI Quick Actions.
  - Fine-tune base models further and deploy custom models for inference through OCI Data Science AI Quick Actions.
  - Currently, you can register any model supported by virtual LLM, next generation inference, or text-embedding inference containers in AI Quick Actions.

<img width="1094" height="898" alt="Screenshot from 2026-09-21 08-10-30" src="https://github.com/user-attachments/assets/873d1911-e601-4ca8-8fcc-22b540455963" />

## 3.4 OCI Supercluster with Nvidia Blackwell and Hopper GPUs

- **Superclusters**: Built using H200, B200, and GB200 GPUs.
- **Performance**:
  - H200: 4X performance of H100 superclusters.
  - B200 and GB200: APEX performance of H100 for AI workloads.
- **Architecture support**: Hopper (H100, H200) and Blackwell (B200, GB200).
- **Purpose**: Designed to accelerate large-scale AI models and LLM workloads.
- **Availability**: Orders being taken; generally available in 2025.
- **Integration**: Used through OCI Data Science for training and deployment of LLMs.

<img width="986" height="783" alt="Screenshot from 2026-09-21 08-10-59" src="https://github.com/user-attachments/assets/620f7daa-7423-4cff-93f4-28fcfe8d1c80" />

## 3.5 GPU Use Case

- **Training**: Model training requires lots of repetitive calculations on huge amounts of data.
- **Inference**: Model inference also requires repetitive calculations; GPUs process many inference tasks in parallel.
- **Batch processing**: Significantly higher throughput compared to CPU; useful for batch processing.
- **Serving multiple requests**: Useful for serving multiple requests simultaneously.
- **Deep learning frameworks**: Optimized for TensorFlow, PyTorch, and ONNX Runtime.
- **LLM training and deployment**:
  - Deploy popular LLMs to VM or bare metal instances powered by GPU through OCI Data Science AI Quick Actions.
  - Fine-tune base models and deploy custom models for inference.
  - Register models supported by virtual LLM, next generation inference, or text-embedding inference containers in AI Quick Actions.
- **Enterprise use cases**: Small, medium, and large use cases supported by OCI's broadening GPU compute lineup (H100N, L40, H200, B200, GB200).

<img width="1107" height="915" alt="Screenshot from 2026-09-21 08-11-22" src="https://github.com/user-attachments/assets/2c8ee437-9eb6-48b8-bff7-c9723318bc53" />

# 4. GPUs and Superclusters in OCI

<img width="1110" height="1009" alt="Screenshot from 2026-09-21 09-33-37" src="https://github.com/user-attachments/assets/dd1f4daf-4ebc-4db6-a1ed-0c99de1f7ad7" />


# 5. Responsible AI

## 5.1 Trustworthy AI

- **Context**: AI is increasingly used in day-to-day work; the question is whether we can trust it.
- **Examples of trust concerns**:
  - Do we trust self-driven cars completely?
  - Do we accept AI-driven disease diagnosis without a second opinion?
- **Guiding principles for AI to be trustworthy**:
  1. **Lawful**: Complying with all applicable laws and regulations.
  2. **Ethical**: Ensuring adherence to ethical principles and values that we uphold as humans.
  3. **Robust**: Both from a technical and social perspective, because even with good intentions, AI systems can cause unintentional harm.

<img width="1114" height="936" alt="Screenshot from 2026-09-21 09-34-06" src="https://github.com/user-attachments/assets/cbc94c92-e5f9-467a-890b-4847de748ae0" />

## 5.2 What are guiding principles for AI to be trustworthy

- **Lawful**: AI systems do not operate in a lawless world. A number of legally binding rules at national and international level apply or are relevant to the development, deployment, and use of AI systems today.
- **Ethical**: AI should ensure adherence to ethical principles and values that we uphold as humans.
- **Robust**: AI should be robust both from a technical and social perspective because even with good intentions, AI systems can cause unintentional harm.
- **Summary**: Trustworthy AI = Lawful + Ethical + Robust.

<img width="993" height="616" alt="Screenshot from 2026-09-21 09-34-54" src="https://github.com/user-attachments/assets/83684f6b-06b1-4f33-ad7c-e91e74e77fea" />

## 5.3 AI Needs to Be Lawful

- **Legal framework**: AI systems do not operate in a lawless world.
- **Applicable rules**: A number of legally binding rules at national and international level apply or are relevant to the development, deployment, and use of AI systems today.
- **What law does**:
  - Prohibits certain actions.
  - Enables others, like protecting rights of minorities or protecting the environment.
- **Domain-specific rules**: Besides horizontally applicable rules, various domain-specific rules exist that apply to particular AI applications.
  - Example: Medical device regulation in the health sector.

<img width="1074" height="597" alt="Screenshot from 2026-09-21 09-35-27" src="https://github.com/user-attachments/assets/e181bf26-8337-4c26-b6e4-4f7f0b768d5f" />

## 5.4 Human Ethics and Fundamental Rights

- **Human dignity**: Every human being possesses an intrinsic worth, which should never be diminished or compromised. Systems should be developed in a manner that respects and protects humans' physical and mental integrity.
- **Freedom of the individual**: A commitment to protect the freedom of expression and the right to private life and privacy.
- **Democracy**: AI systems should serve to maintain and foster democratic processes and respect the choices of individuals. AI systems must not undermine democratic processes or democratic voting systems.
- **Equality**: In AI context, equality entails that the system's operations cannot generate unfairly biased outputs.
- **Citizens' rights**: While we adopt AI, citizens' rights should also be protected.

<img width="1085" height="775" alt="Screenshot from 2026-09-21 09-35-54" src="https://github.com/user-attachments/assets/34b76e3e-ad22-4284-a8e8-3e397cb264d7" />

## 5.5 Ethical Principles and Requirements of Responsible AI

- **AI ethics derived from human ethics and fundamental rights** — three main principles:
  1. AI should be used to help humans and allow for oversight.
  2. It should never cause physical or social harm.
  3. Decisions taken by AI should be transparent and fair and also should be explainable.
- **Mapping ethical principles to Responsible AI requirements**:
  - **Human-centric design**: AI systems should follow human-centric design principles and leave meaningful opportunity for human choice. This means securing human oversight.
  - **Safety and security**: AI systems and environments in which they operate must be safe and secure. They must be technically robust and should not be open to malicious use.
  - **Fairness**: The development, deployment, and use of AI systems must be fair, ensuring equal and just distribution of both benefits and costs. AI should be free from unfair bias and discrimination.
  - **Explainability**: Decisions taken by AI, to the extent possible, should be explainable to those directly and indirectly affected.

<img width="1085" height="775" alt="Screenshot from 2026-09-21 09-36-17" src="https://github.com/user-attachments/assets/301c4210-7681-4fa1-965d-1b9803bbd935" />

## 5.6 Responsible AI Cycle and Roles

- **Implementation process**:
  1. **Governance**: A governance structure needs to be put in place.
  2. **Policies and procedures**: Develop a set of policies and procedures to be followed.
  3. **Compliance**: Once implemented, ensure compliance by regular monitoring and evaluation.
- **Typical roles involved**:
  - **Developers**: Build the AI systems.
  - **Deployers**: Deploy the AI systems.
  - **End users**: Use the AI systems.
- **Key challenges in using AI in health**:
  - **Fairness and lack of bias**: AI systems are only as good as the data they are trained on. If that data is predominantly from one gender or racial group, the AI systems might not perform as well on data from other groups.
  - **Transparency and explainability**: AI systems often make decisions based on complex algorithms that are difficult for humans to understand. As a result, patients and healthcare providers can have difficulty trusting the decisions made by the AI.
  - **Regular evaluation**: Systems must be regularly evaluated to ensure that they are performing as intended and not causing harm to patients.

<img width="1085" height="775" alt="Screenshot from 2026-09-21 09-36-39" src="https://github.com/user-attachments/assets/68f29847-70b2-4192-b370-efc17ec432d9" />

<img width="1109" height="910" alt="Screenshot from 2026-09-21 09-37-13" src="https://github.com/user-attachments/assets/b7f8d4a7-c84b-42cd-ad1a-8e3277bcb05d" />

