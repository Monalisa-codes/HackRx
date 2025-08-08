# 🧠 LLM-Powered Document Intelligence System

A hackathon project that uses **Large Language Models (LLMs)** to process natural language queries and retrieve **relevant, context-aware information** from large unstructured documents — such as policy documents, contracts, and emails — going beyond simple keyword matching to deliver **semantic understanding**.

---

## 🚀 Objective

Given a query such as:

> `"46-year-old male, knee surgery in Pune, 3-month-old insurance policy"`

The system will:

1. **Parse and structure** the query to identify key entities  
   *(e.g., age, procedure, location, policy duration)*

2. **Search and retrieve** the most relevant clauses from the documents  
   *(semantic similarity search with context awareness)*

3. **Evaluate retrieved clauses** to make an informed decision  
   *(e.g., approve/reject a claim, calculate payout)*

4. **Return a structured JSON** containing:
   - `decision`: Approval status  
   - `amount`: If applicable  
   - `justification`: Explanation with references to exact clauses

---

## 📂 Key Features

- **Multi-format document ingestion** — PDF, Word, plain text, email content  
- **Robust query interpretation** — Handles vague, incomplete, or conversational queries  
- **Explainable AI decisions** — Outputs exact clause references for transparency  
- **Structured JSON responses** — Ready for downstream system integration  

---

## 🛠️ Tech Stack

| Component            | Tools / Libraries |
|----------------------|-------------------|
| **Backend**          | Python, FastAPI / Flask |
| **LLMs**             | OpenAI GPT, LLaMA (Hugging Face Transformers), Gemini |
| **Document Parsing** | PyMuPDF, python-docx, email-parser |
| **Vector Search**    | FAISS / Pinecone |
| **Embeddings**       | SentenceTransformers / OpenAI embeddings |
| **Database**         | MongoDB / PostgreSQL |

---

## ⚙️ Workflow

### 1. **Document Ingestion**
- Upload documents  
- Extract and clean text  
- Chunk into segments and generate embeddings  

### 2. **Query Understanding**
- Parse query for key entities  
- Generate query embeddings  

### 3. **Semantic Retrieval**
- Search vector database for top-matching document chunks  

### 4. **LLM Reasoning**
- Provide retrieved context + query to LLM  
- Let LLM determine the decision and reasoning  

### 5. **Structured Output**
Example:
```json
{
  "decision": "Approved",
  "amount": 50000,
  "justification": "Clause 12.3 covers knee surgery for policyholders with more than 3 months coverage."
}
