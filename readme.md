# DocuMind Analyst AI

A local Streamlit app for chatting with multiple PDFs using LangChain, FAISS, and Ollama.

## How It Works

![PDF LangChain Diagram](./docs/PDF-LangChain.jpg)

1. Reads uploaded PDFs and extracts text using `PyPDF2`.
2. Splits the text into chunks (`CharacterTextSplitter`).
3. Creates embeddings locally with Ollama (`nomic-embed-text`) and stores them in a `FAISS` index.
4. Retrieves relevant chunks for your question and generates an answer using `llama3.2` via Ollama.

## Setup

1. Clone the repository and install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Install [Ollama](https://ollama.com) (or via Homebrew on macOS):
   ```bash
   brew install ollama
   ```

3. Start Ollama and pull the required models:
   ```bash
   ollama serve
   ollama pull nomic-embed-text
   ollama pull llama3.2
   ```

## Usage

Run the Streamlit app:
```bash
streamlit run app.py
```

1. Open the local URL shown in the terminal (usually `http://localhost:8501`).
2. Upload one or more PDF files in the sidebar and click **Process**.
3. Ask questions about your documents in the text input.

## License

Released under the [MIT License](https://opensource.org/licenses/MIT).
