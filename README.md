# Course & Study Assistant – Complete Integrated System

**A Capstone Submission for the Digital Egypt Pioneers Initiative (DEPI)**

Developed as part of the **Generative & Agentic AI Systems Training Track** under the Digital Egypt Pioneers Initiative (DEPI), this project is the final capstone submission for **Module 11 – Session 3: Complete Integrated System**.

## Overview

The Course & Study Assistant is a Retrieval-Augmented Generation (RAG) and conversational memory application designed to help students interact with course-related information.

The system combines document retrieval, semantic search, vector databases, conversational memory, and Large Language Models (LLMs) to generate context-aware responses based on available course documents and information shared earlier in a conversation.

This project demonstrates the practical application of the concepts and engineering skills acquired throughout the DEPI training program.

## Features

- **Retrieval-Augmented Generation (RAG):** Retrieves relevant information from a custom course knowledge base.
- **Vector Database:** Uses ChromaDB to store and retrieve document embeddings.
- **Semantic Embeddings:** Uses `all-MiniLM-L6-v2` from Sentence Transformers.
- **Conversational Memory:** Stores and recalls information shared by users across multiple conversation turns.
- **LLM Integration:** Uses the Groq API for response generation.
- **REST API:** Provides an agent endpoint through FastAPI.
- **Error Handling:** Handles invalid requests and backend connection failures.
- **Health Check:** Provides an endpoint to verify backend availability.

## System Architecture

The system follows a simple RAG-based architecture with conversational memory.

```text
                 User Request
                      |
                      v
                FastAPI Backend
                      |
                      v
                Agent Processing
                      |
             +--------+--------+
             |                 |
             v                 v
        Document RAG      Conversation
         (ChromaDB)         Memory
             |                 |
             +--------+--------+
                      |
                      v
               Context Building
                      |
                      v
                   Groq LLM
                      |
                      v
               Generated Answer
                      |
                      v
                 API Response
```

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| FastAPI | Backend API development |
| ChromaDB | Vector storage and retrieval |
| Sentence Transformers | Text embeddings |
| all-MiniLM-L6-v2 | Embedding model |
| Groq API | LLM inference |
| OpenAI Python SDK | Groq API integration |
| Uvicorn | API server |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Checks backend health |
| POST | `/agent/run` | Sends a goal to the agent |

### Example Request

**Endpoint:** `POST /agent/run`

```json
{
  "goal": "Explain Retrieval-Augmented Generation."
}
```

## Testing & Verification

The system was tested through real backend requests and multiple scenarios.

### 1. Real HTTP Round-Trip

- Successfully started a separate FastAPI server.
- Verified that the backend became ready.
- Sent a real HTTP request to the agent endpoint.
- Received a successful `200 OK` response containing a generated RAG-based answer.

### 2. Error Handling

Tested two different failure scenarios:

- **Empty Goal:** The backend returned a `422 Unprocessable Content` response because the request did not contain a valid goal.
- **Incorrect Port:** The application detected that the backend could not be reached and returned a connection error message.

Both scenarios were handled with distinct error messages.

### 3. Multi-Turn Conversational Memory

Tested a three-turn conversation to verify that the assistant could remember information shared earlier.

The assistant successfully remembered:

- Midterm exam score: **70/100**
- Assignment average: **85/100**

It recalled these scores in subsequent turns and explained that no grading weights or additional grading information had been provided.

### 4. Server Management

Verified that the server could be shut down cleanly after completing the tests.

## Project Structure

```text
Course-Study-Assistant/
│
├── full_api.py
├── Copy_of_Module11_Session3_Assignment.ipynb
└── README.md
```

## Setup & Installation

Follow these steps to run the backend locally.

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd Course-Study-Assistant
```

### 2. Install Dependencies

```bash
pip install fastapi uvicorn chromadb sentence-transformers requests openai python-dotenv
```

### 3. Configure the Groq API Key

The application requires a Groq API key for LLM inference.

Set your API key as an environment variable.

**Windows PowerShell:**

```powershell
$env:GROQ_API_KEY="your_groq_api_key"
```

**Linux / macOS:**

```bash
export GROQ_API_KEY="your_groq_api_key"
```

Never upload
