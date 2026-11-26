# DocuChat – AI-Powered Document Assistant

DocuChat is an AI-powered document assistant that allows users to upload PDF and DOCX files and interact with their content through a conversational interface.

The application uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from uploaded documents and generate context-aware responses using Large Language Models (LLMs).

## Features

- **Document Upload:** Upload PDF and DOCX files.
- **Conversational AI:** Ask questions about uploaded documents.
- **RAG Pipeline:** Retrieve relevant document content to provide context-aware answers.
- **Vector Search:** Use FAISS to store and retrieve document embeddings.
- **Conversation History:** Store and retrieve chat history using MongoDB.
- **Cloud Storage:** Store uploaded documents in Amazon S3.
- **Session Management:** Maintain separate conversation sessions.
- **LLM Integration:** Connect to language models through OpenRouter.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | Frontend interface |
| FastAPI | Backend API |
| LangChain | LLM orchestration and RAG pipeline |
| OpenRouter | LLM and embeddings API access |
| FAISS | Vector storage and similarity search |
| MongoDB | Conversation history persistence |
| AWS S3 | Document storage |
| Boto3 / AWS Wrangler | AWS integration |

## Architecture

DocuChat consists of two main components:

### Frontend

Built with Streamlit, the frontend provides the user interface for uploading documents and interacting with the AI assistant.

### Backend

Built with FastAPI, the backend handles document uploads, communication with AWS S3, document processing, vector embeddings, retrieval, and LLM responses.

### RAG Workflow

1. The user uploads a PDF or DOCX document through Streamlit.
2. The frontend sends the document to the FastAPI backend.
3. The backend uploads the document to Amazon S3.
4. The backend retrieves and loads the document from S3.
5. LangChain splits the document into smaller text chunks.
6. OpenRouter provides embeddings for the document content.
7. FAISS creates a vector store to enable similarity-based retrieval.
8. The user submits a question through the chat interface.
9. Relevant document chunks are retrieved and passed to the language model.
10. The generated response is returned to the frontend.
11. Conversation history is stored in MongoDB.

## Project Structure

```text
DocuChat/
│
├── backEnd/
│   └── main.py
│
├── frontEnd/
│   ├── app.py
│   └── temp/
│
├── .gitignore
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.10 or higher
- An OpenRouter API key
- An AWS account with an S3 bucket
- A MongoDB connection string
- Git

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/egg899/DocuChat.git
cd DocuChat
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file for the backend configuration.

Required environment variables:

```env
OPENROUTER_API_KEY=your_openrouter_api_key

MONGO_URI=your_mongodb_connection_string

S3_KEY=your_aws_access_key
S3_SECRET=your_aws_secret_key
S3_BUCKET=your_s3_bucket_name
S3_REGION=your_aws_region
S3_PATH=your_s3_folder_path
```

**Important:** Never commit your `.env` file or expose API keys, AWS credentials, or database connection strings.

### 5. Configure the backend URL

In `frontEnd/app.py`, configure `BACKEND_URL` to point to your running FastAPI backend.

```python
BACKEND_URL = "http://127.0.0.1:8000"
```

For remote development, use your configured backend tunnel URL instead.

## Running the Application

Open two terminal windows from the project root directory.

### Terminal 1 – Start the FastAPI backend

```bash
uvicorn backEnd.main:app --reload
```

The backend API will be available at:

```text
http://127.0.0.1:8000
```

FastAPI interactive documentation:

```text
http://127.0.0.1:8000/docs
```

### Terminal 2 – Start the Streamlit frontend

```bash
streamlit run frontEnd/app.py
```

Streamlit will open the application in your browser.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/uploadFile` | Uploads a document to Amazon S3 |
| POST | `/chat` | Processes user questions and generates responses |

## Future Improvements

- Improve document processing and retrieval.
- Add support for additional document formats.
- Improve conversation management.
- Replace deprecated LangChain calls with the recommended `invoke()` interface.
- Improve error handling and API validation.
- Enhance the user interface.

## Author

**Alberto Germán Verissimo**

- GitHub: [github.com/egg899](https://github.com/egg899)
- Portfolio: [albertoverissimo.com/portfolio](https://albertoverissimo.com/portfolio)

---

*This project was developed as part of my practical learning journey in Python, AI Engineering, Large Language Models, and Retrieval-Augmented Generation (RAG).* 