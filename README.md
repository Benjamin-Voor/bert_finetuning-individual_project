![A photograph of Bert from Sesame Street](BERT-projects-final-1.jpeg)

# Fine-Tuning BERT for IMDB Sentiment Classification

### Instructor: <a href="https://floridapoly.edu/faculty/bios/paniz-abedin/">Assistant Professor Dr. Paniz Abedin</a>
### Date: 20 April, 2026
### Course Name: Applied Deep Learning
### Course ID: CAP 4613-01
### By: Benjamin Voor

## Abstract

This project demonstrates fine-tuning a BERT-style transformer model for the IMDB sentiment classification task. The notebook loads the IMDB movie review dataset, preprocesses text for sequence classification, and adapts a pre-trained transformer model to distinguish between positive and negative sentiment. The goal is to show how transfer learning can be applied to natural language understanding using Hugging Face Transformers and PyTorch.

## Overview

The main implementation is contained in the Jupyter notebook:

- `VoorBenjamin_imdb_bert_project_20April2026_CAP4613_01.ipynb`

Supporting documentation is also included in:

- `BeforeStartingProject_20April2026_CAP4613-01.md`
- `VoorBenjamin_imdb_bert_project_20April2026_CAP4613_01.pdf`
- `Voor_Benjamin_bert_report_17April2026_CAP4613-01.pdf`

## Key Features

- Loads the IMDB dataset using Hugging Face `datasets`
- Uses a pre-trained transformer model for sequence classification
- Fine-tunes on movie review sentiment labels
- Evaluates performance with accuracy and classification metrics
- Includes visualization of model behavior and training results

## Requirements

The notebook installs and imports the required libraries at runtime, including:

- `torch`
- `transformers`
- `datasets`
- `torchvision`
- `dotenv`
- `ipywidgets`
- `accelerate`
- `evaluate`
- `scikit-learn`
- `matplotlib`
- `seaborn`

## Usage

1. Open `VoorBenjamin_imdb_bert_project_20April2026_CAP4613_01.ipynb` in Jupyter Notebook or JupyterLab.
2. Run the cells in order.
3. If prompted to log in to Hugging Face, provide a valid token via `HF_TOKEN` in your environment or via the notebook login flow.
4. Review the training and evaluation sections for model performance and analysis.

## Results

- Successfully fine-tuned a transformer-based model on the IMDB movie review dataset.
- Demonstrates sentiment classification across positive and negative reviews using transfer learning.
- Includes quantitative evaluation metrics and visualizations to support model effectiveness.
- Highlights practical application of Hugging Face Transformers, PyTorch, and model training best practices.

## Lessons Learned

- Gained hands-on experience with transformer fine-tuning and dataset preprocessing for NLP.
- Built familiarity with Hugging Face training workflows, including tokenizer alignment, model adaptation, and evaluation.
- Strengthened debugging and experimentation skills for deep learning pipelines.
- Practiced replicable model development inside a structured Jupyter Notebook environment.

## Notes

- The notebook is the main source of truth for this project.
- The selected model is based on the Hugging Face Transformers library and is intended for educational fine-tuning on a classification task.
- This repository is not packaged as a library; it is designed as a course project notebook with supporting documentation.

## Contact

Benjamin Voor

- GitHub: [Benjamin-Voor](https://github.com/Benjamin-Voor)
- LinkedIn: https://www.linkedin.com/in/benjamin-voor-31a270204

