# NLP Open Data Morocco

An end-to-end Natural Language Processing (NLP) project that transforms real-world textual data from Morocco's national open data portal into structured, cleaned, and numerical representations.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-26%20practical%20recipes-2563EB)

## Overview

This project was developed as part of the **Master's in Artificial Intelligence and Applications**. It implements 26 practical NLP recipes across three Jupyter notebooks, using real data from [data.gov.ma](https://data.gov.ma/).

The objective is to understand the complete text-processing workflow, from collecting raw data to extracting meaningful numerical features and learning word representations.

## Workflow

```mermaid
flowchart LR
    A["data.gov.ma"] --> B["01 · Data Extraction"]
    B --> C["02 · Text Preprocessing & EDA"]
    C --> D["03 · Feature Engineering"]
    D --> E["Numerical Features & Word Embeddings"]
```

## Notebooks

| Notebook | Recipes | Main topics |
| :--- | :---: | :--- |
| [01 — Data Extraction](01_extraction.ipynb) | 8 | CKAN API, PDF, Word, JSON, HTML, regular expressions, string manipulation and web scraping |
| [02 — Text Preprocessing](02_preprocessing.ipynb) | 10 | Case normalization, punctuation, stop words, standardization, spelling correction, tokenization, stemming, lemmatization, EDA and preprocessing pipeline |
| [03 — Feature Engineering](03_features.ipynb) | 8 | One-hot encoding, count vectorization, n-grams, co-occurrence, hashing, TF-IDF, Word2Vec and FastText |

## Dataset

The corpus is collected from the Moroccan open data portal through its public CKAN API. It consists of dataset titles and descriptions, rather than the complete contents of the underlying datasets.

- **Source:** [data.gov.ma](https://data.gov.ma/)
- **API:** [CKAN package_search](https://data.gov.ma/data/api/3/action/package_search)
- **Corpus:** 100 dataset metadata records in the recorded run.
- **Language:** French-oriented preprocessing.
- **Traceability:** Dataset identifiers, source URLs, licenses and retrieval dates are retained.
- **Additional sources:** PDF and Word resources published on the portal, plus its HTML catalogue.

## Results


| Metric | Result |
| :--- | ---: |
| Documents collected | 100 |
| Dataset cards extracted via web scraping | 20 |
| Words before filtering | 5,044 |
| Processed vocabulary | 320 |
| Count vector matrix | 100 × 320 |
| TF-IDF matrix | 100 × 320 |
| Hashing matrix | 100 × 1,024 |
| Embedding models trained | 3 |
| Executed code cells | 28 |

### Exploratory Data Analysis

The frequency distribution and document length analysis provide an initial overview of the corpus.

![Exploratory data analysis](results/eda.png)

The word cloud highlights the most frequent terms after filtering.

![Word cloud](results/wordcloud.png)

### Word Embeddings

Three models are trained on the processed corpus: CBOW, Skip-Gram, and FastText. Principal Component Analysis (PCA) is used to visualize a selection of their word vectors in two dimensions.

| CBOW | Skip-Gram |
| :---: | :---: |
| ![CBOW PCA](results/cbow_pca.png) | ![Skip-Gram PCA](results/skipgram_pca.png) |

![FastText PCA](results/fasttext_pca.png)

## Technology Stack

| Category | Libraries |
| :--- | :--- |
| Data collection | Requests, Beautiful Soup |
| Document extraction | pypdf, python-docx |
| Data processing | NumPy, pandas, SciPy |
| NLP preprocessing | NLTK, pyspellchecker, Simplemma |
| Feature engineering | scikit-learn |
| Word embeddings | Gensim |
| Visualization | Matplotlib, WordCloud |
| Development environment | Python 3.12, Jupyter Notebook |

## Project Structure

```text
NLP_Open_Data_Morocco/
├── 01_extraction.ipynb
├── 02_preprocessing.ipynb
├── 03_features.ipynb
├── data/
│   ├── raw/                 # Downloaded source files (generated locally)
│   ├── corpus.csv           # Collected metadata
│   ├── processed.csv        # Preprocessed corpus
│   └── scraped_datasets.csv # Structured HTML extraction
├── results/                 # Visualizations, matrices and trained models
├── requirements.txt
├── .gitignore
└── README.md
```

Generated data, model binaries and sparse matrix files are excluded from Git by default. Running the notebooks recreates these files.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Ben10-L/NLP_Open_Data_Morocco.git
cd NLP_Open_Data_Morocco
```

### 2. Create a virtual environment

Python 3.12 is recommended.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Execute the notebooks

Open the project in VS Code or Jupyter, select the Python interpreter from `.venv`, and run all cells in the following order:

1. `01_extraction.ipynb`
2. `02_preprocessing.ipynb`
3. `03_features.ipynb`

An internet connection is required for the initial data collection and, if needed, the NLTK stop-word resources. Existing local source files are reused by default. Set `REFRESH = True` in the extraction notebook to retrieve an updated catalogue.

## Reproducibility and Limitations

- The catalogue is updated over time, so results may differ when collecting a new sample.
- Direct dependency versions are pinned in `requirements.txt`.
- The notebooks include recorded execution outputs; the provided run completed all 28 code cells in IPython without errors.
- The corpus contains metadata, not full documents from all 100 datasets.
- Automatic spelling correction is demonstrated separately to reduce the risk of changing valid acronyms and proper names.
- Embedding models are trained locally for educational purposes. The small corpus is not sufficient to establish generalizable semantic performance.
- The HTML scraping step depends on the portal's page structure.

## Data Attribution

The data originates from [Morocco's national open data portal](https://data.gov.ma/). The collected catalogue records indicate the Open Data Commons Open Database License (ODbL). Individual documents and resources may have additional terms; consult their original source and verify redistribution rights before publishing cached data or document contents.
