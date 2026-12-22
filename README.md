
# NLP Insurance Agent

A natural language processing system designed to answer questions about Turkish vehicle insurance (Kasko) policies using AI agents and retrieval-augmented generation (RAG).

## Overview

This project implements an intelligent insurance assistant that can understand and respond to questions about vehicle insurance policies in Turkish. The system uses advanced NLP techniques to extract information from insurance policy documents and provide accurate, contextual answers.

##  Features

-   **Document Processing**: Extracts and processes information from Anadolu Sigorta's insurance policy PDF
-   **RAG Architecture**: Implements Retrieval-Augmented Generation for accurate information retrieval
-   **AI Agent System**: Uses intelligent agents to handle complex queries
-   **Benchmark Testing**: Includes comprehensive performance evaluation
-   **Turkish Language Support**: Fully optimized for Turkish insurance terminology

##  Project Structure

```
NLP_insurance_agent/
├── ai_agent.ipynb              # Main notebook with AI agent implementation
├── kasko_kitapcigi_01_2024.pdf # Turkish vehicle insurance policy document
├── project report.pdf          # Detailed project documentation
├── benchmark_results.json      # Performance metrics and test results
├── requirements.txt            # Python dependencies
└── README.md                   # This file

```

##  Getting Started

### Prerequisites

-   Python 3.8+
-   Jupyter Notebook
-   Groq API Key
-   GPU recommended for optimal performance (optional)

### Installation

1.  Clone the repository:

```bash
git clone https://github.com/yyg27/NLP_insurance_agent.git
cd NLP_insurance_agent

```

2.  Install dependencies:

```bash
pip install -r requirements.txt

```

3.  Launch Jupyter Notebook:

```bash
jupyter notebook ai_agent.ipynb

```

## Usage

1.  Open `ai_agent.ipynb` in Jupyter Notebook
2.  Put your Groq API key in a `.env` file as `GROQ_API_KEY=...`
3.  Run the cells sequentially to initialize the agent
4.  Input your insurance-related questions in Turkish
5.  The system will retrieve relevant information and generate accurate responses

### Example Queries

-   "Kasko sigortası nedir?"
-   "Trafik sigortası ile kasko arasındaki fark nedir?"
-   "Mini onarım teminatı neleri kapsar?"
-   "Cam hasarı teminatı nasıl çalışır?"
-   "Ferdi kaza sigortası primleri nasıl hesaplanır?"

## Performance & Benchmarking

The agent is evaluated on 50 Turkish questions (15 easy, 20 medium, 15 hard; 10 of the hard ones are out of scope for the booklet). Results are written to `benchmark_results.json`.

### Evaluation Metrics

-   **Correctness**: An LLM judge (`llama-3.3-70b-versatile`) compares each answer with the reference answer: 1, 0.5 or 0
-   **Hallucination Rate**: Share of answers the judge finds stating a fact, number or limit that the retrieved excerpts do not support
-   **Keyword Coverage**: Share of the question's keywords that appear in the answer
-   **Response Time**: Average time per question, including every agent step

Questions that fail with an error count as 0.

### Benchmark Results

To be re-measured. The numbers published earlier (70% correctness, 0% hallucination) came from a scorer that gave every answer a fixed 0.7 and only looked for hedge words, and they were labelled with the wrong model. The `benchmark_results.json` in the repo is from that run. Run the benchmark cells in the notebook to get real numbers.

### Question Categories

-   Coverage (kapsam)
-   Limits (limit)
-   Procedures (prosedür)
-   Exclusions (istisna)
-   Services (hizmet)
-   Out of scope (questions the booklet does not answer)

##  Technical Stack

-   **LLM**: Groq `llama-3.1-8b-instant` in a ReAct loop (Thought, Action, Observation)
-   **Vector Database**: ChromaDB, saved to `chroma_db/` (delete it after changing the PDF)
-   **Document Processing**: LangChain `PyPDFLoader` and `RecursiveCharacterTextSplitter`
-   **Embeddings**: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`

##  Documentation

For detailed information about the system architecture, methodology, and results, please refer to `project report.pdf`.


## Authors
- Yusuf Yiğit Gültekin 2023556458




----------


