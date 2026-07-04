# Multimodal Jewelry Search using CLIP & FAISS

## Overview

This project implements an AI-powered multimodal image retrieval system that enables semantic search over jewelry designs using natural language. Instead of relying on keyword matching, the system generates vector embeddings using OpenAI's CLIP model and performs efficient similarity search with FAISS.

Users can describe a jewelry design in natural language (e.g., "gold floral necklace with pearls"), and the system retrieves the most visually similar images.

## Features

- Semantic image search using natural language
- CLIP-based image and text embeddings
- High-performance vector search with FAISS
- Metadata management for retrieved designs
- Interactive Gradio web interface
- Fast retrieval from large image collections

## Tech Stack

- Python
- Transformers (CLIP)
- PyTorch
- FAISS
- Gradio
- Pillow
- NumPy
- Pandas

## Workflow

1. Load jewelry images.
2. Generate image embeddings using CLIP.
3. Store embeddings in a FAISS vector database.
4. Convert user text queries into embeddings.
5. Perform nearest-neighbor search.
6. Retrieve and display the most relevant jewelry designs.

## Applications

- E-commerce product search
- Visual product recommendation
- Image retrieval systems
- Fashion technology
- AI-powered catalog search

## Future Improvements

- Image-to-image search
- Hybrid metadata + vector search
- Cloud deployment
- User feedback-based ranking
- RAG integration for conversational product search

## Author

**Venaya**
