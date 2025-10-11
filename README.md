# 📘 Multimodal RAG System

A Retrieval-Augmented Generation (RAG) system that processes both text and images from PDF documents using unified multimodal embeddings for intelligent question-answering across visual and textual content.

## 🧭 Overview

This project extracts text and images from PDF documents, generates unified embeddings using CLIP (Contrastive Language-Image Pre-training), and stores them in a FAISS vector database for efficient similarity search. The system then uses Google's Gemini API to provide context-aware answers to queries based on retrieved multimodal content.

## ✨ Key Features

- 📄 **PDF Processing**: Extracts both text and images from PDF documents using PyMuPDF (fitz)
- 🧲 **Unified Embeddings**: Uses CLIP model to create embeddings in a shared vector space for both text and images
- 🚀 **Efficient Retrieval**: FAISS vector store for fast similarity search across multimodal content
- 🧠 **Intelligent QA**: Google Gemini integration for generating answers from retrieved context
- 🖼️ **Multimodal Context**: Combines text excerpts and images when answering user queries

## 🛠️ Tech Stack

- 🐍 **Python 3.10+**
- 📄 **PyMuPDF (fitz)**: PDF text and image extraction
- 🧲 **CLIP (Transformers)**: Multimodal embeddings
- 🗂️ **FAISS**: Vector similarity search
- 🔗 **LangChain**: Document processing and text splitting
- 🤖 **Google Generative AI (Gemini)**: Question-answering
- 🔥 **PyTorch**: CLIP model inference
- 🧮 **NumPy**: Array operations
