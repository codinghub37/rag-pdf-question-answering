# 📄 RAG PDF Question Answering System

A Retrieval-Augmented Generation (RAG) application that enables intelligent question answering from PDF documents. The project uses **LangChain**, **ChromaDB**, **HuggingFace Embeddings**, and **Groq LLM** to retrieve relevant document chunks and generate accurate, context-aware responses.

---

## 🚀 Features

* Load PDF documents
* Split documents into manageable chunks
* Generate vector embeddings
* Store embeddings in ChromaDB
* Perform semantic document retrieval
* Generate AI-powered answers using Groq LLM
* End-to-end RAG pipeline implementation

---

## 🛠️ Tech Stack

* Python
* LangChain
* ChromaDB
* HuggingFace Embeddings
* Sentence Transformers
* Groq LLM
* PyPDF
* Jupyter Notebook

---

## 📁 Project Structure

```text
rag-pdf-question-answering/
│── rag.ipynb
│── telecom_guide.pdf
│── requirements.txt
│── .env
└── README.md
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/codinghub37/rag-pdf-question-answering.git
```

### Navigate to the Project

```bash
cd rag-pdf-question-answering
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file in the project root and add your Groq API key:

```env
GROQ_API_KEY=your_api_key_here
```

---

## ▶️ Run the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `rag.ipynb` and run all cells.

---

## 📚 Workflow

1. Load the PDF document.
2. Split the document into text chunks.
3. Generate embeddings using HuggingFace.
4. Store embeddings in ChromaDB.
5. Retrieve relevant chunks based on the user's query.
6. Pass the retrieved context to the Groq LLM.
7. Generate an accurate, context-aware answer.

---

## 💡 Applications

* Document Question Answering
* AI Knowledge Base
* Customer Support
* Enterprise Search
* Retrieval-Augmented Generation (RAG)
* Intelligent Document Assistant

---

## 📜 License

This project is open-source and intended for educational and learning purposes.


⭐ If you found this project helpful, consider giving it a star on GitHub!
