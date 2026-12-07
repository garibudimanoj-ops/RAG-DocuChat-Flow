# RAG DocuChat 💬📄

A beginner-friendly practice project built with **LangChain** that lets you load a local document (like a PDF or text file) using its file path and ask questions about it in plain English.

Instead of manually scrolling through long notes or files to find information, you can simply chat with your document. The application uses Retrieval-Augmented Generation (RAG) to search your file and generate accurate answers grounded strictly in your text.

## ✨ Features
* **Direct File Path Loading:** Easily point the script to any local PDF or `.txt` file on your computer.
* **Natural Q&A:** Ask questions about your document in plain English.
* **Context-Aware Answers:** Uses LangChain to retrieve exact information from your file, preventing the AI from making things up.

## 🛠️ Tech Stack
* **Language:** Python
* **Framework:** LangChain
* **Vector Store / Embeddings:** *(e.g., FAISS / ChromaDB — update with what you used)*
* **LLM:** *(e.g., OpenAI / Google Gemini / Ollama — update with your model)*

## 🔄 How It Works
1. **Load & Split:** LangChain reads the document from your given file path and splits the text into smaller, manageable chunks.
2. **Embed & Store:** The text chunks are converted into embeddings and saved in a vector database for fast searching.
3. **Retrieve:** When you ask a question, the app finds the most relevant chunks from your document.
4. **Generate:** LangChain passes your question and the matching text to the LLM to write a clear, accurate answer.

## 🚀 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd rag-docuchat
   ```

2. **Install the required packages:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up your API key:**
   Create a `.env` file in the root folder and add your key:
   ```env
   OPENAI_API_KEY=your_api_key_here
   ```

4. **Add your document file path:**
   Open `app.py` (or your main Python file) and update the file path variable with the location of your document:
   ```python
   file_path = "path/to/your/document.pdf"
   ```

5. **Run the script:**
   ```bash
   python app.py
   ```

---
*Created as a hands-on learning project to understand LangChain, vector embeddings, and RAG pipelines.*
