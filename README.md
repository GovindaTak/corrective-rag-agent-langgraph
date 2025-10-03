# 🤖 Corrective RAG System with LangGraph  

This project implements an **Agentic Corrective RAG (Retrieval-Augmented Generation)** pipeline using **LangGraph**.  
The chatbot agent is designed from scratch to ensure **high-quality answers** by evaluating retrieval context, rephrasing queries when necessary, and augmenting responses with web search.  

---

## 🚀 Project Objective
To build a **multi-user chatbot agent** that:  
- Retrieves knowledge from vector databases.  
- Evaluates if retrieved context is sufficient.  
- Rephrases queries and searches the web if data is missing.  
- Generates reliable answers using LLMs.  
- Maintains a **state-driven workflow** for corrective intelligence.  

---

## ⚙️ Workflow (CRAG – Corrective RAG System)

1️⃣ **Retrieval Node** → Fetches relevant documents from ChromaDB.  
2️⃣ **Grade Node** → Evaluates context correctness (`yes`/`no`).  
3️⃣ **Conditional Edge** →  
   - If context is **sufficient**, move directly to response generation.  
   - If context is **insufficient**, pass through **Rephrase + Web Search**.  
4️⃣ **Rephrase Node** → Rewrites the query for better context search.  
5️⃣ **Search-on-Web Node** → Augments missing info using Tavily Search API.  
6️⃣ **Generate Response Node** → Produces the final LLM-based answer.  
7️⃣ **End** → Returns structured response.  

---

## 🧪 Implementation Stages  

### 1️⃣ Data Preparation & Retrieval
- Extracted Wikipedia dump (JSONL.GZ).  
- Chunked documents using **RecursiveCharacterTextSplitter**.  
- Stored embeddings with **ChromaDB**.  

### 2️⃣ Retrieval & Grading
- Retrieval node fetches relevant chunks.  
- Grade node checks correctness with a **PydanticOutputParser**.  

### 3️⃣ Conditional Flow
- If retrieval is valid → directly generate response.  
- If invalid → rephrase + web search.  

### 4️⃣ Query Rephrasing & Web Search
- Rephrased query for better retrieval.  
- Augmented with **Tavily Search API**.  

### 5️⃣ Response Generation
- Final node generates structured answer from refined context.  

---

## 🎯 Use Cases
- 📰 **Knowledge Bots** – Reliable Q&A with corrective retrieval.  
- 💼 **Enterprise Search** – Context validation before final response.  
- 👩‍🏫 **Education Tutors** – Verified answers for students.  
- 📊 **Business Assistants** – Context-aware decision support.  

---

## 🧠 Skills Learned
From this project, I gained practical knowledge of:  

- ✅ Building **Corrective RAG pipelines**.  
- ✅ Using **LangGraph StateGraph** for agent flow.  
- ✅ Designing **grading nodes** to validate retrieval quality.  
- ✅ Implementing **conditional edges** for dynamic routing.  
- ✅ Integrating **Tavily Web Search API** with LangChain.  
- ✅ Creating **multi-step agent pipelines** from scratch.  
- ✅ Working with embeddings, ChromaDB, and structured outputs.  

---

## 🛠 Tech Stack
- Python 3.9+  
- LangChain + LangGraph  
- OpenAI LLMs  
- ChromaDB  
- Tavily Web Search API  

---

## ▶️ How to Run
1. Clone the repo:  
   
   git clone https://github.com/GovindaTak/corrective-rag-agent-langgraph.git
   cd corrective-rag-agent-langgraph

2. Install dependencies:


3. Add your API keys:

   * `OPENAI_API_KEY`
   * `TAVILY_API_KEY`

4. Run the chatbot:


---

## 📜 License

MIT License – free to use and extend.

---

## 🙌 Author

👤 Govinda Tak
🔗 [GitHub Profile](https://github.com/GovindaTak)

```

