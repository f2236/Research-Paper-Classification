# Research Paper Classification with Transformers

![Python](https://img.shields.io/badge/Python-NLP-3776AB) ![Hugging Face](https://img.shields.io/badge/Transformers-Zero--Shot-FFD21E)

A Google Colab workflow that categorizes research papers using their titles and abstracts with the `facebook/bart-large-mnli` zero-shot classification model.

## Capabilities
- Five research categories: deep learning, computer vision, reinforcement learning, NLP and optimization.
- CSV and JSON input, batched GPU inference and annotated ZIP export.

## Usage
Open `catergorization automation.py` in a Colab notebook, enable a CUDA GPU and execute the installation and processing cells. Input records require `title` and `abstract` fields. Work on copies of input files because the workflow rewrites them. No benchmark accuracy is claimed.
