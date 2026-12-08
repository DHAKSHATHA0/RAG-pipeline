# PDF RAG Pipeline — Cosine Similarity Retrieval

An end-to-end Retrieval-Augmented Generation (RAG) project that accepts a PDF as
its knowledge base, extracts and chunks the text, creates embeddings, retrieves
the most relevant chunks using **cosine similarity**, and optionally generates
a grounded answer with an OpenAI-compatible LLM.

## Pipeline

1. Load a PDF with PyMuPDF.
2. Extract text page by page.
3. Split text into overlapping chunks and retain page metadata.
4. Embed chunks using `sentence-transformers/all-MiniLM-L6-v2`.
5. Embed the user's question.
6. Calculate cosine similarity between the question vector and every chunk.
7. Select the top-k chunks.
8. Pass the question and retrieved context to the LLM.
9. Return an answer with source page references.

> This implementation uses `sklearn.metrics.pairwise.cosine_similarity` directly.
> Embeddings are L2-normalized. For larger collections, normalized vectors can
> be stored in FAISS `IndexFlatIP` (inner product on normalized vectors equals
> cosine similarity).

## Project structure

```text
pdf-rag-cosine/
├── data/
│   └── .gitkeep
├── RAG_Pipeline.ipynb
├── main.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Setup

Python 3.10 or newer is recommended.

```bash
git clone <your-public-repository-url>
cd pdf-rag-cosine

python -m venv .venv
# Windows PowerShell:
.venv\\Scripts\\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate

pip install -r requirements.txt
```

Place your own text-based PDF inside `data/`. For example: `data/handbook.pdf`.

## Run the Python application

```bash
python main.py --pdf data/handbook.pdf
```

Ask a single question:

```bash
python main.py --pdf data/handbook.pdf --question "Summarize the main topic"
```

Tune retrieval:

```bash
python main.py --pdf data/handbook.pdf --top-k 5 --chunk-size 1000 --overlap 150
```

## Enable LLM answer generation

Create an environment variable before running the script.

Windows PowerShell:

```powershell
$env:OPENAI_API_KEY="your-api-key"
```

macOS/Linux:

```bash
export OPENAI_API_KEY="your-api-key"
```

Optional model override:

```bash
export OPENAI_MODEL="gpt-4o-mini"
```

Without an API key, the pipeline still performs retrieval and prints the matching
passages. Do not commit API keys to GitHub.

## Run the Jupyter notebook

```bash
jupyter notebook RAG_Pipeline.ipynb
```

Run the cells from top to bottom. Set `PDF_PATH` to the path of your PDF.

## Cosine similarity

For vectors A and B:

```text
cosine_similarity(A, B) = (A · B) / (||A|| × ||B||)
```

A larger score indicates a smaller angle / greater directional similarity
between the embedding vectors. It is a semantic similarity score, not a
probability that an answer is correct.

## Important limitations

- Scanned/image-only PDFs need OCR before text extraction. This project detects
  the absence of extractable text and reports it.
- Character-based chunking is intentionally simple and easy to understand.
  Production systems may use token-aware or sentence-aware chunking.
- Similarity retrieval finds relevant passages; it does not guarantee that the
  generated answer is correct. Review the cited source pages.
- The first run downloads the embedding model from Hugging Face.

## Publish as a public GitHub repository

1. Create a new repository on GitHub and choose **Public**.
2. Do not initialize it with a README if you plan to push this folder as-is.
3. From this project folder, run:

```bash
git init
git add .
git commit -m "Build PDF RAG pipeline with cosine similarity"
git branch -M main
git remote add origin https://github.com/<your-username>/pdf-rag-cosine.git
git push -u origin main
```

The `data/` folder is intentionally kept empty; do not upload private PDFs or
API keys to a public repository.
