📰 Text Summarizer using Transformers

This project implements an abstractive text summarizer using Hugging Face's transformers library. The model is trained and evaluated on the CNN/DailyMail v3.0.0 dataset, a widely used benchmark for news article summarization.

📚 Dataset

Name: CNN/DailyMail

Version: 3.0.0

Details:

Train: ~287K examples

Validation: ~13K examples

Test: ~11K examples

Each example contains:

article: Full news article

highlights: Human-written summary

⚙️ Features

Loads and preprocesses CNN/DailyMail v3.0.0 dataset

Fine-tunes a pre-trained Seq2Seq Transformer model (e.g., BART/T5)

Includes ROUGE score evaluation

Supports GPU training on Kaggle

Model saving and inference on new text
📊 Example

Article (truncated):

The U.S. economy grew at a rate of 2.3 percent in the last quarter...

Generated Summary:

The U.S. economy expanded modestly, reflecting consumer spending and job gains.

📌 Notes

Training was done in a Kaggle environment with GPU acceleration.

The project disables Weights & Biases (WANDB) for simplicity.
