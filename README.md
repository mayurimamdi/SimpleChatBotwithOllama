 A compact Retrieval-Augmented Generation (RAG) setup that lets you ask questions about your PDFs/TXTs/MDs.  
 - **Retrieval**: LangChain loaders → chunking → HuggingFace embeddings
 - → **FAISS** (persistent vector store)
 - - **Generation**:
   - - **Notebook/Colab**: Transformers (FLAN-T5) – no servers or API keys
     - - **Local** (optional): Ollama (e.g., `llama3.1:8b`) for higher-quality synthesis  > Why both stacks?
       - > **LlamaIndex** = quickest path to a working retriever (few lines, great for prototyping).
         > > **LangChain + FAISS** = full control & persistence (great for scale and fine-tuning).
         > > ---  ## Repo structure
