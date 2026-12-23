# Supreme Court Judgment Recommendation System

An AI-powered legal research application that retrieves relevant
passages from Supreme Court of Pakistan judgments using semantic search
and generates context-based responses with a Retrieval-Augmented
Generation (RAG) pipeline.

## Features

-   Loads Supreme Court judgments from `.txt` files.
-   Splits documents into overlapping text chunks.
-   Generates semantic embeddings using `BAAI/bge-small-en-v1.5`.
-   Stores and searches embeddings in Qdrant.
-   Retrieves the five most relevant passages for a legal query.
-   Generates a response using `EleutherAI/gpt-neo-1.3B`.
-   Provides a simple Flask web interface.

## Tech Stack

Python · LangChain · Hugging Face · BGE Embeddings · Qdrant · GPT-Neo
1.3B · Flask · ngrok · Google Colab

## Project Workflow

``` text
Supreme Court Judgment TXT Files
              |
       Document Loading
              |
        Text Chunking
       (450 / 100 overlap)
              |
      BGE Embeddings
              |
       Qdrant Vector DB
              |
       User Legal Query
              |
       Semantic Search
        (Top 5 Passages)
              |
        GPT-Neo 1.3B
              |
       Generated Response
              |
        Flask Web App
```

## Run in Google Colab

1.  Open `Supreme_Court_Judgment_Recommendation.ipynb` in Google Colab.
2.  Upload your `archive.zip` file to the Colab session. It should
    contain the judgment `.txt` files.
3.  Run the notebook's code cell.
4.  Enter your Qdrant URL, Qdrant API key, and ngrok authentication
    token when prompted.
5.  Wait for the documents and models to load.
6.  Open the public ngrok URL printed at the end.

## Run in VS Code

The notebook can be opened and edited in VS Code with the **Python** and
**Jupyter** extensions installed. Select a Python kernel to work with
notebook cells.

The provided notebook is configured for Google Colab paths and
Colab-style package installation. To run it locally, adapt the archive
path, dependency installation, and credentials for your local
environment.

## Configuration

The notebook expects:

-   `archive.zip` containing `.txt` judgment files.
-   A Qdrant instance and API key.
-   An ngrok authentication token.

Credentials are entered interactively and are not stored in the
notebook. Never commit API keys, tokens, or private legal documents to
GitHub.

## Important Notes

-   The system retrieves relevant **passages**, not necessarily five
    complete judgments.
-   GPT-Neo 1.3B may produce incomplete or inaccurate legal
    explanations. Verify case names, citations, statutory references,
    and relevant passages against original judgments.
-   This project is a legal research aid, not a substitute for advice
    from a qualified lawyer.
-   The notebook uses a 384-dimensional embedding collection. If you
    change the embedding model, recreate the Qdrant collection with the
    correct vector dimensions.
-   Large document collections and model downloads may require
    substantial RAM, disk space, and processing time. A GPU runtime is
    recommended.

## Repository Structure

``` text
supreme-court-judgment-recommendation/
├── Supreme_Court_Judgment_Recommendation.ipynb
└── README.md
```

📄 License
This project was developed as part of an academic course project during the 5th semester of the BS Computer Science program at Salim Habib University. All rights reserved.
