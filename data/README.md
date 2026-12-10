# Dataset source and changes

The CSV files in this directory come from the [Bitext Customer Support LLM Chatbot Training Dataset](https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset), published by Bitext. They are shared under the [Community Data License Agreement – Sharing, Version 1.0](https://cdla.dev/sharing-1-0/).

| Files | Changes from the upstream CSV |
| --- | --- |
| `raw/dataset.csv` | Re-exported through pandas with a row-index column. |
| `processed/train.csv`, `processed/validation.csv`, `processed/test.csv` | Cleaned instruction and response text, selected and renamed columns, added Qwen chat formatting, and split rows by intent into training, validation, and test sets. |

Run the [data preparation notebook](../notebooks/01_eda_preprocessing.ipynb) from the `notebooks` directory to regenerate these files.
