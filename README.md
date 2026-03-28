## AI Document Analysis Pipeline

###  Overview
Built an end-to-end NLP pipeline to process, analyze, and retrieve insights from unstructured documents using Python, PostgreSQL, and Qdrant vector database.

---

### Key Features
- Document ingestion and preprocessing pipeline  
- Text parsing, chunking, and embedding using NLP models  
- Semantic search with vector database (Qdrant)  
- REST API built with FastAPI for querying results  
- Scalable architecture using Docker  

---

### Tech Stack
- Python  
- PostgreSQL  
- Qdrant  
- FastAPI  
- Docker  
- Sentence Transformers  

---

###  Results
- Processed 300+ documents  
- Enabled fast semantic document search  
- Improved data retrieval and accessibility  

---

###  How to Run (Mac/Windows/Linux)

```bash
docker-compose up -d
pip install -r requirements.txt
python storage/init_db.py
python ingestion/sec_ingest.py
python processing/run_pipeline.py
uvicorn api.server:app --reload
