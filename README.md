# Project Title

LLM Text Preprocessing Foundations -- Embeddings

This project implements the foundational preprocessing steps required to
build Large Language Models (LLMs), based on Chapter 2 of *Build a Large
Language Model (From Scratch)* by Sebastian Raschka. The notebook
demonstrates tokenization, sliding-window dataset construction, and
embedding generation using PyTorch, along with conceptual explanations
and a small experimental analysis.

## Getting Started

These instructions will allow you to run the notebook locally for
development and testing purposes.

### Prerequisites

-   Python 3.10+
-   Jupyter Notebook or JupyterLab
-   PyTorch
-   tiktoken
-   NumPy

Install dependencies:

pip install torch tiktoken numpy notebook

### Installing

1.  Clone the repository:

git clone https://github.com/sebRedi/llm-embeddings-from-scratch
cd https://github.com/sebRedi/llm-embeddings-from-scratch

1.  Install dependencies:

pip install torch tiktoken numpy notebook

3.  Launch Jupyter:

jupyter notebook

4.  Open and run:

embeddings.ipynb

Run all cells from top to bottom.

### End-to-End Validation

-   Run all cells without errors.
-   Confirm:
    -   Text loads correctly
    -   Token IDs are generated
    -   Sliding window produces samples
    -   Embedding layer outputs correct tensor shapes
    -   Experiment prints sample counts

### Conceptual Validation

The notebook includes explanation sections covering:

-   Why tokenization is necessary
-   Why sliding windows improve learning
-   Why embeddings encode semantic meaning
-   How embeddings relate to neural network optimization and agentic
    systems

## Deployment

No deployment required. The notebook can run locally or in cloud
environments such as AWS SageMaker or Google Colab.

## Built With

-   Python
-   PyTorch
-   tiktoken
-   NumPy
-   Jupyter Notebook

## Contributing

Created for academic purposes as part of a Machine Learning Bootcamp
embedded in a Digital Transformation and Enterprise Architecture course.

## Versioning

Follows standard semantic versioning if tags are created.

## Authors

Sebastian Galvis Briceño

## License

Educational use only.

## Acknowledgments

-   Sebastian Raschka -- *Build a Large Language Model (From Scratch)*
-   Course instructor and bootcamp materials
