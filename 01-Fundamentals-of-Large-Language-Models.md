# LLMs

## 1. Overview

This module introduces Large Language Models (LLMs) and their core concepts.
It provides a technical yet accessible explanation of what LLMs are, how they work, and the main mechanisms behind them.

## 2. 📝 What Is a Language Model?

A language model is a probabilistic model of text.

That means it computes the probability distribution of possible next words in a sentence based on the words that came before.

### Example

“I wrote to the zoo to send me a pet. They sent me a ___.”

A language model:

- Knows a vocabulary (a fixed set of words).
- Assigns a probability to each word that could fill in the blank.
- Generates probabilities only for words inside its vocabulary.

## 3. 🔡 What Makes a Model “Large”?

LLMs (Large Language Models) are not fundamentally different from regular language models — they just have more parameters.

- The term “large” refers to the number of parameters (weights) in the model.
- There is no strict threshold that defines when a model becomes “large.”
- For example, models like BERT are sometimes referred to as LLMs, even though they are smaller compared to GPT-type models.

## 4. ⚙️ What Can LLMs Do?

When given a sequence of words (a prefix), an LLM:

- Computes a distribution over the next possible words.
- Generates text probabilistically based on that distribution.

The key questions we explore are:

- Can we influence this distribution?
- What mechanisms exist to control or change it?
- How do we generate text from these probabilities?




