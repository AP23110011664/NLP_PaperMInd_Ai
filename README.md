# PaperMind AI – Research Paper Analyzer

PaperMind AI is a Streamlit-based research paper analysis application built with Python and Natural Language Processing (NLP). It helps students and researchers process academic papers, extract useful information, review summaries and insights, compare papers, and export analysis reports.

## Overview

Research papers can be lengthy and difficult to review. PaperMind AI provides a single workspace to extract text from research PDFs or supported paper URLs, identify key information, generate summaries, explore keywords, and compare papers.

The application includes user authentication and a persistent research library so users can revisit previously analyzed papers.

## Features

### 1. Research paper ingestion
- Upload and analyze multiple PDF files.
- Fetch papers from supported URLs, including supported arXiv, ACM, IEEE, and DOI sources.
- Extract PDF text and metadata using a multi-library parsing strategy.

### 2. NLP-based paper analysis
- Extract keywords using YAKE.
- Identify named entities using spaCy.
- Detect broad research domains using keyword-based classification.
- Extract the paper title and abstract using metadata and text heuristics.
- Calculate basic document statistics such as word count and page count.

### 3. Summaries and research insights
- Quick, bullet-style summary.
- Student-oriented summary view.
- Executive summary using the configured BART summarization pipeline when available, with a fallback to extracted text.
- Technical overview based on the source text.
- One-glance overview of the research problem, method, result, and significance.
- Generated strengths, weaknesses, future-scope suggestions, applications, viva questions, presentation points, and resume points.

### 4. Paper comparison
- Compare between two and five uploaded papers.
- Generate a semantic similarity matrix.
- Identify shared and paper-specific keywords.
- Display comparison visualizations.

The similarity engine uses Sentence-BERT when available, with TF-IDF and Jaccard similarity fallbacks.

### 5. Analytics and visualizations
- Keyword frequency chart.
- Keyword word cloud.
- Reading-complexity gauge.
- Similarity heatmap for paper comparison.
- Comparison radar visualization.

### 6. Research library and account management
- Register and log in with password hashing using bcrypt.
- Store paper metadata and analysis details in SQLite.
- Search previously analyzed papers.
- Load, star, and delete saved papers.
- Switch between dark and light themes.

### 7. Export reports
Export analysis in:
- PDF
- DOCX
- TXT
- CSV
- JSON

## Technology Stack

| Area | Technologies |
|---|---|
| Language | Python |
| User interface | Streamlit |
| PDF extraction | PyMuPDF, pdfplumber, PyPDF2 |
| NLP | spaCy, NLTK |
| Keyword extraction | YAKE |
| Summarization | Hugging Face Transformers, BART |
| Semantic similarity | Sentence-BERT, scikit-learn |
| Topic modelling utilities | Gensim, scikit-learn |
| Data processing | NumPy, Pandas |
| Visualizations | Plotly, Matplotlib, WordCloud |
| Database | SQLite |
| Authentication | bcrypt |
| Report generation | ReportLab, python-docx |

## Project Structure

```text
research-paper-analyzer/
├── app.py
├── config.py
├── requirements.txt
├── README.md
├── analyzer.db
├── modules/
│   ├── analytics.py
│   ├── comparator.py
│   ├── database.py
│   ├── exporter.py
│   ├── insights.py
│   ├── nlp_engine.py
│   ├── nlp_pipeline.py
│   ├── pdf_parser.py
│   ├── pdf_reader.py
│   ├── similarity.py
│   ├── summarizer.py
│   ├── topic_model.py
│   ├── url_fetcher.py
│   └── utils.py
└── ui/
    ├── components.py
    └── styles.py
```

## Getting Started

### Prerequisites

- Python 3.10 or later
- pip
- Internet access for installing dependencies and downloading NLP models
- Sufficient RAM and storage for Transformer models

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd research-paper-analyzer
```

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Install the spaCy English model

```bash
python -m spacy download en_core_web_sm
```

Some NLP components may download additional model files or NLTK resources the first time they are used.

### 5. Run the application

```bash
streamlit run app.py
```

Streamlit will display a local URL in the terminal. Open that URL in your browser.

## Application Workflow

1. Create an account or log in.
2. Upload one or more research PDFs, or submit a supported research-paper URL.
3. Let the application extract the paper text and metadata.
4. Review the generated summaries, keywords, entities, domain information, and insights.
5. Explore analytics or compare two to five papers.
6. Export the report in the required format.
7. Revisit saved papers from the research history.

## Configuration

Application settings are defined in `config.py`, including:

- Application name and version.
- Upload, export, and data directories.
- spaCy model name.
- Maximum upload size setting.
- Summarization model and abstractive summarization toggle.
- Default UI theme.
- SQLite database path.

The configured summarization model is `facebook/bart-large-cnn`. Transformer models can require substantial memory and may take time to download and initialize.

## Important Implementation Notes

- The current student-friendly summary and some one-glance fields use placeholder/template content; they should not be treated as fully model-generated findings.
- Research insights are currently generated using rule-based templates rather than a dedicated generative AI model.
- The technical summary view currently displays an excerpt of the extracted source text.
- The reading-complexity visualization currently receives a fixed difficulty value in the application flow.
- Although OCR-related packages are listed in the dependencies, the active PDF extraction function uses PyMuPDF, pdfplumber, and PyPDF2; scanned-PDF OCR is not implemented in that extraction path.
- URL fetching depends on the accessibility and structure of the source website. Not every DOI or publisher page will expose a downloadable PDF.
- Semantic similarity is a text-similarity measure and should not be interpreted as proof that two papers make the same scientific claims.

## Potential Future Enhancements

- Add question answering grounded in the uploaded paper.
- Implement retrieval-augmented generation (RAG) for paper-specific conversations.
- Replace template-based insights with evidence-grounded model outputs.
- Improve scanned-PDF OCR support.
- Add citation and reference extraction.
- Add multilingual paper analysis.
- Improve evaluation of summary quality and extraction accuracy.
- Add deployment configuration and automated tests.

## License

Add the license that applies to your repository before distributing the project. Do not assume that a license declared in an earlier README applies unless the repository includes that license.

---

**PaperMind AI**  
*Turning lengthy research papers into structured, accessible research insights.*
