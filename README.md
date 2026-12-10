# ChromaDB Basics

## About the Project
This repository contains my learning and practical implementation of ChromaDB, an open-source vector database used to store, manage, and retrieve data efficiently.

The goal is to understand vector database fundamentals and learn how ChromaDB is used in AI applications and Retrieval-Augmented Generation (RAG).

## Topics Covered

- Introduction to ChromaDB
- Creating ChromaDB Client
- Creating Collections
- Adding Documents
- Storing Metadata
- Retrieving Documents
- Updating Documents
- Deleting Documents
- Vector Similarity Search
- Metadata Filtering
- Document Filtering
- Using ChromaDB in RAG Applications

## Technologies Used

- Python
- ChromaDB
- Jupyter Notebook
- Vector Databases

## Installation

Install ChromaDB using pip:

```bash
pip install chromadb
```

Import the library:

```python
import chromadb
```

## Basic Example

```python
import chromadb

# Create ChromaDB client
client = chromadb.Client()

# Create collection
collection = client.create_collection(name="my_collection")

# Add documents
collection.add(
    ids=["1", "2"],
    documents=[
        "Python is a programming language",
        "Machine Learning is a branch of AI"
    ]
)

# Retrieve documents
result = collection.get()

print(result)
```

## Metadata Filtering Example

```python
result = collection.get(
    where={"category": "AI"}
)

print(result)
```

Metadata filtering helps retrieve documents based on specific conditions.

## Project Structure

```text
ChromaDB-Basics/
│
├── notebooks/
│   ├── chromadb_basics.ipynb
│   └── metadata_filtering.ipynb
│
└── README.md
```

## Learning Objectives

- Understand how vector databases work.
- Learn document storage and retrieval.
- Understand metadata and filtering operations.
- Perform similarity searches.
- Build a foundation for RAG applications.

## Resources

- [Official ChromaDB Documentation](https://docs.trychroma.com/)
- [ChromaDB GitHub Repository](https://github.com/chroma-core/chroma)

## Author

**Aman Lamje**

GitHub: [aman66757](https://github.com/aman66757)

---

*This repository is part of my journey in learning Generative AI, Vector Databases, and Retrieval-Augmented Generation (RAG).*
