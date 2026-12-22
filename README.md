# RAG ChatBot

A question-answering chatbot that answers from a set of PDF lecture notes (CTSE: cloud, microservices, DevOps and machine learning) using Retrieval-Augmented Generation. It is a single Jupyter notebook designed to run in Google Colab.

## How it works

1. **Load:** `PyPDFLoader` reads the PDF.
2. **Split:** `CharacterTextSplitter` breaks it into chunks (size 500, overlap 100).
3. **Embed and store:** `all-MiniLM-L6-v2` embeds the chunks, which are stored in a FAISS index.
4. **Retrieve and answer:** a LangChain `RetrievalQA` chain passes the most relevant chunks to `gpt-4o-mini`.

The prompt tells the model to use only the retrieved context, answer in at most three sentences, and say "I don't know" when the notes don't contain the answer.

## Requirements

- A Google account (for Colab and Drive)
- An OpenAI API key
- A PDF to query (the notes are not included in this repo)

## Setup

1. Open `RagChatBot_GPT4o.ipynb` in Google Colab.
2. Upload your PDF to Google Drive at `MyDrive/ChatBot/ALL_CTSE_Notes.pdf`, or change the path in the `PyPDFLoader` cell.
3. Create a `.env` file in the Colab working directory (`/content`):

   ```
   OPENAI_API_KEY=your-key-here
   ```

4. Run the cells in order.

The notebook was built with LangChain 0.3.24 and uses imports that are deprecated and due for removal in 1.0. If you get import errors, change the install cell to:

```
!pip install openai "langchain<1.0" "langchain-community<1.0" faiss-cpu pypdf python-dotenv sentence-transformers
```

## Usage

The last cell starts a chat loop. Type a question, or `bye` to exit.

```
User : What is cloud computing
AI BOT : Cloud computing is a style of computing that delivers scalable and elastic IT-enabled capabilities as a service using internet technologies. ...
```

Each question is answered independently; the bot does not remember earlier messages.

## Running locally

Skip the Google Drive cell, point `PyPDFLoader` at a local PDF, and put `.env` next to the notebook.
