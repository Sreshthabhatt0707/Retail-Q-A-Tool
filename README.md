# Retail-Q-A-Tool
🛍️ Retail Q&A Tool — Gen AI-powered Retail Knowledge Assistant

The Retail Q&A Tool is a Generative AI application that enables natural language question-answering over retail business data. It combines LangChain, ChromaDB, and Streamlit to deliver intelligent insights from structured and unstructured retail data stored in MySQL.

🚀 Key Features

AI-driven Q&A: Ask retail-related questions (e.g., “How many total tshirts fo we have?”) and get precise, context-aware answers.

MySQL Integration: Fetches accurate responses from live business data stored in a MySQL database.

ChromaDB for Vector Search: Stores and retrieves semantically relevant data using ChromaDB as a vector database.

Hugging Face Embeddings: Uses the sentence-transformers/all-MiniLM-L6-v2 model to generate embeddings for efficient similarity matching.

LangChain Framework: Orchestrates prompt handling, retrieval, and LLM-based reasoning.

Streamlit UI: Provides an intuitive web interface for querying and visualizing results.

Configurable and Extensible: Easily adaptable to new datasets or different LLM providers (e.g., OpenAI, Google GenAI).

🧠 Tech Stack

Python

LangChain

Streamlit

MySQL

ChromaDB

Hugging Face Sentence Transformers

dotenv (for configuration management)

💡 How It Works

Retail data is stored in MySQL.

The tool creates vector embeddings of all few shot examples been fetched from MYSQL DB using all-MiniLM-L6-v2 and stores them in ChromaDB vectorestore.

When a user submits a query via the Streamlit UI, LangChain retrieves relevant example SQL queries from few shots given using semantic similarity search.

The selected context is passed to the LLM, which generates a coherent, natural language answer for the SQL results created for user query.

The final response is displayed interactively on the dashboard.