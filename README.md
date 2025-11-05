# Neuroscience-Tutor-Bot

This is a domain-specific question-answering chatbot designed to help users learn about neuroscience. The project was inspired by the Neuroscience Worlds podcast, and it leverages real podcast transcripts to build a practical, hands-on understanding of embeddings, vector databases, and text generation.


## Overview

I collected transcripts from various neuroscience podcasts on YouTube.

The transcripts were processed and converted into embeddings using Sentence Transformers from Hugging Face.

The embeddings were then stored in a FAISS vector database for efficient semantic retrieval.

When a user asks a question about neuroscience, the system retrieves the most relevant information from the vector database and generates an answer.

For text generation, I used Mistral 7B Instruct(v0.2) from Hugging Face.

## Purpose

This project is built from scratch as a learning exercise to understand:

How to create and manage vector embeddings.

How to store and query data in a vector database.

How to integrate a domain-specific knowledge base with a text generation model.

It is primarily intended as a practice project for understanding the pipeline of domain-specific AI chatbots.

## Technologies Used

Hugging Face Sentence Transformers – for generating embeddings.

FAISS – for the vector database to store embeddings.

Hugging Face Mistral 7B Instruct‑v0.2 – for generating human-readable answers.

Python – main programming language.
