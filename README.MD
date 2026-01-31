1. Architecture Overview
Your Research Agent will be a microservice that:
Ingests: PDFs from ArXiv or uploads
Processes: Extracts text, chunks it, stores in vector DB
Analyzes: Uses RAG to answer questions across papers
Integrates: Communicates with the supervisor (LangGraph) via API
Copy
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Supervisor    │────▶│  Research Agent  │────▶│   Vector DB     │
│  (LangGraph)    │     │  (Your Service)  │     │  (Chroma/Pine)  │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                │
                                ▼
                        ┌──────────────────┐
                        │   ArXiv API      │
                        │   Gemini/Claude  │
                        └──────────────────┘
2. Complete Tech Stack
Core Stack (Required)
Framework: FastAPI (API layer) + LangChain (LLM framework) + LangGraph (agent workflows)
LLM: Google Gemini 1.5 Pro (2M context) or Anthropic Claude 3.5 Sonnet
Vector DB: ChromaDB (local dev) → Pinecone (production)
Embeddings: OpenAI text-embedding-3-large or sentence-transformers/all-MiniLM-L6-v2 (free)
PDF Parsing: unstructured[all-docs] (best quality) + pymupdf (backup/fast)
State Store: Redis (checkpoints) or PostgreSQL
Additional Tools
Search: arxiv Python library + Tavily (for web search)
Monitoring: LangSmith (trace agent decisions)
Container: Docker + Docker Compose

Python Dependencies
```bash
# Core
pip install fastapi uvicorn python-multipart pydantic python-dotenv

# LangChain & LangGraph
pip install langchain langchain-core langchain-community langchain-anthropic langchain-google-genai langgraph

# Vector DB
pip install chromadb pinecone-client

# PDF Processing
pip install unstructured[all-docs] pymupdf pdf2image pytesseract

# Embeddings & ML
pip install openai sentence-transformers tiktoken

# Utilities
pip install arxiv requests beautifulsoup4 aiohttp redis sqlalchemy

# Development
pip install pytest black isort mypy jupyter
```

research_agent/
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI entry point
│   ├── config.py            # Environment variables
│   ├── models.py            # Pydantic schemas
│   ├── agent/
│   │   ├── __init__.py
│   │   ├── graph.py         # LangGraph workflow definition
│   │   ├── nodes.py         # Agent node functions
│   │   ├── state.py         # State management
│   │   └── prompts.py       # Prompt templates
│   ├── services/
│   │   ├── __init__.py
│   │   ├── pdf_processor.py # PDF extraction & chunking
│   │   ├── vector_store.py  # Chroma/Pinecone operations
│   │   ├── llm_service.py   # LLM initialization
│   │   └── arxiv_client.py  # ArXiv search
│   └── api/
│       ├── __init__.py
│       ├── routes.py        # HTTP endpoints
│       └── dependencies.py  # FastAPI dependencies
├── tests/
│   └── test_agent.py
├── notebooks/               # For experimentation
│   └── prototyping.ipynb
├── data/                    # Local storage
│   ├── uploads/            # Uploaded PDFs
│   └── chroma_db/          # Vector DB persistence
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── requirements.txt
├── .env.example
└── README.md