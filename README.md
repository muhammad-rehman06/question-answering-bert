# Question Answering with BERT
An extractive Question Answering system built by fine-tuning BERT on the SQuAD dataset using Hugging Face Transformers.
The model takes a question and a context passage and predicts the answer span directly from the context.

## Project Overview
Question Answering is an NLP task where a model is given a question and a passage of text and must identify the answer.
In this project, BERT is fine-tuned for extractive Question Answering. Instead of generating a new answer, the model predicts the start and end positions of the answer within the provided context.

## Dataset
The project uses the **SQuAD (Stanford Question Answering Dataset)**.
Each example contains:
- A question
- A context passage
- One or more possible answer texts
- The character position of the answer in the context

Dataset:
[rajpurkar/squad](https://huggingface.co/datasets/rajpurkar/squad)

## Model
The project uses:
- **Base model:** `bert-base-uncased`
- **Task:** Extractive Question Answering
- **Framework:** PyTorch
- **Library:** Hugging Face Transformers

The fine-tuned model is available on Hugging Face:
[rehmanAhmad18/bert-qa-squad](https://huggingface.co/rehmanAhmad18/bert-qa-squad)

## Approach
The project follows this pipeline:

```text
SQuAD Dataset
      ↓
Question + Context
      ↓
BERT Tokenization
      ↓
Handling Long Contexts
      ↓
Fine-tuning BERT
      ↓
Start / End Token Prediction
      ↓
Answer Extraction
      ↓
Evaluation
