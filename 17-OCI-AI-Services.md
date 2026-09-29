# 1. Language Intro

## 1.1 OCI Language

# 2. Speech Intro

## 2.1 OCI Speech

# 3. Vision Intro

## 3.1 OCI Vision

# 4. Document Understanding

---

.\
.\
.\
.\
.

---

# 1. Language Intro

### Overview
- **Purpose**: Analyzes unstructured text.
- **Models**: Provides models trained on industry data to perform language analysis.
- **No expertise needed**: No data science experience required.

### Five Main Capabilities

#### 1. Language Detection
- Detects the language of the text.
- Recognizes **75 languages**, from Afrikaans to Welsh.

#### 2. Entity Recognition
- Identifies entities such as:
  - Names
  - Places
  - Dates
  - Emails
  - Currency
  - Organizations
  - Phone numbers
- **14 types** in all.

#### 3. Sentiment Analysis
- Identifies the sentiment of the text.
- **Aspect-level sentiment**: Different sentiments for different aspects, not just one sentiment for the entire block of text.
  - Example: "The food was great, but the service sucked."
    - Food → positive sentiment
    - Service → negative sentiment
- **Sentence-level sentiment**: Analyzes the sentiment for every sentence.

#### 4. Key Phrase Extraction
- Identifies key phrases in the text that represent the important ideas or subjects.

#### 5. Text Classification
- Classifies the general topic of the text.
- **600 categories and subcategories** available.

# 2. Speech Intro

### Overview
- **Purpose**: Unlocks data in audio tracks by converting speech to text.
- **Technology**: Uses Oracle's time-tested acoustic language models to provide highly accurate transcription for audio or video files across multiple languages.
- **How it works**: Automatically transcribes audio and video files into text using advanced deep learning techniques.
- **No expertise needed**: No data science experience required.
- **Processing**: Processes data directly in object storage.
- **Output**: Generates timestamped, grammatically accurate transcriptions.

### Key Features

#### Language Support
- Currently supports **English, Spanish, and Portuguese**.
- More languages coming in the future.

#### Batching Support
- Multiple files can be submitted with a single call.

#### Blazing Fast Processing
- Can transcribe **hours of audio in less than 10 minutes**.
- **How**: Chunks audio into smaller segments, transcribes each segment, then joins them back together into a single file.

#### Confidence Score
- Provides a confidence score **per word** and **per transcription**.

#### Punctuation
- Punctuates transcriptions to make the text more readable.
- Allows downstream systems to process the text with less friction.

#### SRT File Support
- **SRT**: The most popular closed caption output file format.
- With SRT support, users can add closed captions to their video.

#### Normalization
- Makes transcribed text more readable to resemble how humans write.
- Normalizes things like:
  - Addresses
  - Times
  - Numbers
  - URLs
  - And more
- **Example**: Literally transcribed text vs. normalized text where the number is changed from words to numeric symbols.

#### Profanity Filtering
- Can **remove**, **mask**, or **tag** profanity in output text.
  - **Remove**: Replaces the word with asterisks.
  - **Mask**: Same as remove, but retains the first letter.
  - **Tag**: Leaves the word in place but provides tagging in the output data.

# 3. Vision Intro

### Overview
- **Definition**: A computer vision service that works on images.
- **Two main capabilities**:
  1. Image Analysis
  2. Document AI

### Image Analysis
- Analyzes photographic images.

#### Object Detection
- Detects objects inside an image using a **bounding box**.
- Assigns a **label** to each object with an **accuracy percentage**.
- Also locates and extracts text that appears in the scene (e.g., on a sign).

#### Image Classification
- Assigns **classification labels** to the image by identifying the major features in the scene.

#### Custom Models
- One of the most powerful capabilities of image analysis.
- In addition to pretrained models, users can **retrain the models with their own unique data** to fit their specific needs.

# 4. Document Understanding

### Overview
- **Definition**: A second major capability of OCI Vision used for working with document images.
- **Supported formats**: PDFs, document image types (JPEG, PNG, TIFF), and photographs containing textual information.

### Features

#### Text Recognition (OCR)
- Also known as **OCR** (Optical Character Recognition).
- Extracts text from images.
- Handles non-trivial scenarios:
  - Handwritten text
  - Tilted documents
  - Shaded documents
  - Rotated documents

#### Document Classification
- Classifies documents into **10 different types**.
- Based on:
  - Visual appearance
  - High-level features
  - Extracted keywords
- **Useful for**: Processing a document based on its classification (e.g., invoice, receipt, resume).

#### Language Detection
- Analyzes the **visual features of text** to determine the language.
- Does not rely on the text itself.

#### Table Extraction
- Identifies tables in documents.
- Extracts their content in **tabular form**.

#### Key Value Extraction
- Finds values for **13 common fields** and line items in receipts.
- Examples:
  - Merchant name
  - Transaction date


