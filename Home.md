## 🧠 Semantic Search Over News Articles – Technical Overview

### 📌 Project Summary

This project enables users to upload news articles and search them based on **semantic meaning** instead of just keywords. It leverages **natural language embeddings** and a **vector database** to match queries with articles that are similar in meaning, even if they use different words.

---

### 🧩 Core Technologies

#### 1. **Sentence Transformers**
- **Library**: `sentence-transformers`
- **Purpose**: Converts text (articles and queries) into **numerical vector embeddings** that represent semantic meaning.
- **Model Used**: `all-MiniLM-L6-v2` (a small, efficient BERT-based model with 384-dimensional output)
- **Why**: This allows semantic comparison between texts, rather than relying on exact keyword matches.

#### 2. **Vector Database (FAISS or Chroma)**
- **FAISS**: Developed by Facebook AI, optimized for fast **approximate nearest neighbor (ANN)** searches in high-dimensional vector spaces.
- **Chroma**: A newer vector DB designed for **ease of use**, with support for metadata and more advanced filtering.
- **Use Case**: Store embeddings of uploaded articles, and later **quickly find the ones closest in meaning** to a search query.

#### 3. **Django Framework**
- **Web Framework**: Handles user interaction, API endpoints for uploading articles and querying search.
- **Advantages**: Mature ecosystem, clean MVC architecture, built-in ORM, easy to expose REST-like APIs.

---

### ⚙️ How It Works

#### 📝 Step 1: Article Upload
- A user uploads a news article through an API.
- The system processes and stores the article's **title and content** in a relational database.

#### 🧠 Step 2: Embedding Generation
- When an article is uploaded, its content is passed through the Sentence Transformer model.
- The model outputs a **fixed-size vector** representing the meaning of the article.
- This vector is stored in the vector DB (FAISS or Chroma), along with the article's ID.

#### 🔍 Step 3: Semantic Search
- When a user submits a search query, it is also embedded into a vector.
- The system uses FAISS or Chroma to find vectors in the DB that are **closest** to the query vector, based on similarity (typically cosine or L2 distance).
- The corresponding articles are retrieved and returned in order of semantic relevance.

---

### 🚀 Optional Enhancements

- **Vector Caching**: Cache embeddings of frequent queries to avoid recomputation and improve performance.
- **Latency Tracking**: Monitor the time taken for different parts of the pipeline (embedding, search, response).
- **Metadata Filtering**: (If using Chroma) filter results based on article metadata (e.g., date, author, category).
- **Hybrid Search**: Combine keyword and semantic relevance to improve precision.

---

### 📦 System Requirements

- Python 3.8+
- `sentence-transformers`
- `faiss-cpu` or `chromadb`
- `Django`
- `numpy`, `pandas` (optional, for data manipulation)

---

### ✅ Summary

This system brings **intelligent, meaning-based search** to a collection of text documents. It shows how modern NLP techniques can transform traditional keyword search into a smarter, more human-like experience by:
- Representing language as vectors
- Using similarity search to match intent
- Leveraging scalable infrastructure like vector DBs
