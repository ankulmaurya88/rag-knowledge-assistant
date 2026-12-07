# RAG-Based Knowledge Assistant

A document-based question-answering application built using Python, Flask, LangChain, Google Gemini, and FAISS.

The application allows users to upload documents and ask questions about their content. It uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from uploaded documents and generate context-based answers using an LLM.

## 1. Project Overview

The application follows two main workflows:

**1. Document Ingestion Pipeline**
- Upload documents through a Flask API.
- Extract text from uploaded documents.
- Split extracted text into smaller chunks.
- Generate embeddings for the chunks.
- Store the vectors and document data in a FAISS vector database.

**2. Question Answering Pipeline**
- Receive a question through a Flask API.
- Convert the question into an embedding.
- Retrieve the most relevant document chunks from FAISS.
- Combine retrieved chunks into a context.
- Pass the context and question to Google Gemini.
- Return the generated answer as a JSON response.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | REST API development |
| LangChain | RAG application orchestration |
| Google Gemini | LLM-based answer generation |
| Embeddings | Convert text into numerical vectors |
| FAISS | Vector storage and similarity search |
| Python dotenv | Environment variable management |

## 3. Project Structure

```text
rag-knowledge-assistant/
│
├── app.py
├── requirements.txt
├── README.md
├── .env
│
├── rag/
│   ├── __init__.py
│   ├── embeddings.py
│   ├── loader.py
│   ├── splitter.py
│   ├── vector_store.py
│   ├── store.py
│   ├── retriever.py
│   └── qa.py
│
├── routes/
│   ├── upload.py
│   └── ask.py
│
├── uploads/
│
├── knowledeg_databse.faiss
└── knowledeg_databse.pkl
```

### Directory Responsibilities

**app.py**
- Initializes the Flask application.
- Registers the API blueprints.
- Starts the development server.

**rag/**
- `loader.py` — Loads uploaded documents.
- `splitter.py` — Splits documents into smaller chunks.
- `embeddings.py` — Creates text embeddings.
- `vector_store.py` — Saves and loads the FAISS vector database.
- `retriever.py` — Retrieves relevant document chunks.
- `qa.py` — Defines the prompt, Gemini model, and QA chain.
- `store.py` — Holds the QA chain instance.

**routes/**
- `upload.py` — Handles document upload and ingestion.
- `ask.py` — Handles user questions and generates answers.

**uploads/**
- Stores uploaded original documents.

**FAISS database files**
- `.faiss` — Stores the vector index.
- `.pkl` — Stores associated document data and metadata.

## 4. Application Architecture

### Document Ingestion

```text
             User
               |
               v
        Upload Document
               |
               v
        Flask Upload API
               |
               v
        Save Original File
               |
               v
        Document Loader
               |
               v
         Text Extraction
               |
               v
         Text Splitter
               |
               v
          Text Chunks
               |
               v
       Embedding Generation
               |
               v
          FAISS Index
               |
               v
        Save Vector Store
```

### Question Answering

```text
             User
               |
               v
         Ask a Question
               |
               v
         Flask Ask API
               |
               v
       Load FAISS Database
               |
               v
       Question Embedding
               |
               v
      Similarity Search
               |
               v
     Retrieve Top 3 Chunks
               |
               v
       Format Retrieved Context
               |
               v
        Gemini LLM + Prompt
               |
               v
        Generate Answer
               |
               v
         JSON Response
```

## 5. Installation and Setup

### Prerequisites

- Python 3
- pip
- Google Gemini API key

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
cd rag-knowledge-assistant
```

### Step 2: Create a Virtual Environment

```bash
python3 -m venv myven
```

Activate it:

```bash
source myven/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_gemini_api_key
```

Replace the placeholder with your actual API key.

**Important:** Never commit your `.env` file or expose your API key publicly.

### Step 5: Run the Application

```bash
python3 app.py
```

The Flask application will start at:

```text
http://127.0.0.1:5000
```

## 6. API Endpoints

### A. Upload Document

**Endpoint**

```http
POST /upload
```

**Content-Type**

```text
multipart/form-data
```

**Request using cURL**

```bash
curl -X POST http://127.0.0.1:5000/upload \
-F "file=@uploads/auto_scaling_1.txt"
```

**Purpose**

- Receives a document.
- Saves the original file.
- Loads and splits document content.
- Generates embeddings.
- Creates and saves the FAISS vector store.

### B. Ask a Question

**Endpoint**

```http
POST /ask
```

**Content-Type**

```text
application/json
```

**Request Body**

```json
{
  "question": "What is horizontal auto scaling?"
}
```

**Request using cURL**

```bash
curl -X POST http://127.0.0.1:5000/ask \
-H "Content-Type: application/json" \
-d '{"question": "What is horizontal auto scaling?"}'
```

**Purpose**

- Receives the user's question.
- Loads the FAISS vector database.
- Retrieves the three most relevant chunks.
- Passes the retrieved context to Gemini.
- Returns a generated answer.

## 7. Important RAG Concepts Used

| Concept | Purpose |
|---|---|
| Document Loading | Extracts text from uploaded files |
| Chunking | Divides large documents into smaller pieces |
| Embeddings | Converts text into numerical representations |
| Vector Database | Stores and indexes embeddings |
| Similarity Search | Finds relevant chunks for a question |
| Retriever | Returns relevant document chunks |
| Context | Combines retrieved information |
| LLM | Generates an answer using the retrieved context |
| RAG | Connects retrieval with LLM-based generation |

## 8. Hallucination Control

The QA prompt instructs Gemini to:

- Answer using only the provided context.
- Avoid making up information.
- Respond with:

```text
I don't know based on the provided documents.
```

when the answer cannot be found in the retrieved context.

This helps reduce unsupported answers, although it does not guarantee that hallucinations will never occur.

## 9. Current Project Workflow

The application has two primary API operations:

| Operation | Endpoint | Purpose |
|---|---|---|
| Document Upload | `POST /upload` | Ingest and index documents |
| Question Answering | `POST /ask` | Retrieve context and generate answers |

## 10. Future Improvements

- Support multiple document formats.
- Support adding documents to an existing FAISS index.
- Return source documents and metadata with answers.
- Add conversation history.
- Add document deletion and index management.
- Add authentication and authorization.
- Improve error handling and input validation.
- Deploy using Gunicorn and Nginx.

## 11. Learning Outcomes

Through this project, the following concepts are implemented and practiced:

- Building REST APIs using Flask.
- Integrating an LLM using Google Gemini.
- Implementing a Retrieval-Augmented Generation pipeline.
- Generating and storing embeddings.
- Performing similarity search using FAISS.
- Connecting document retrieval with LLM-based answer generation.
- Managing environment variables and backend project structure.

---

**Project:** RAG-Based Knowledge Assistant  
**Backend:** Python + Flask  
**LLM:** Google Gemini  
**Vector Database:** FAISS  
**Framework:** LangChain
