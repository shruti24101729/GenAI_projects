# Financial Question Answering System using Retrieval-Augmented Generation (RAG)

## Overview


**"Financial Question Answering System using Retrieval-Augmented Generation (RAG) and LoRA-Tuned Large Language Models"**

The project aims to build a domain-specific financial assistant capable of answering finance-related questions accurately by combining:

* Retrieval-Augmented Generation (RAG)
* Domain-adapted Embeddings
* QLoRA Fine-Tuned LLMs
* Source-Aware Retrieval
* Multilingual Question Answering (English, Hindi, Hinglish)

Unlike generic LLMs, this system is specifically designed for finance and supports Indian financial concepts such as RBI policies, SEBI regulations, SIP, ELSS, LTCG, NAV, ETF, and more.

---

## Problem Statement

Generic Large Language Models often struggle with financial question answering because:

* Financial terminology is domain-specific.
* Indian finance concepts are underrepresented in pre-trained models.
* Static model knowledge becomes outdated for recent financial information.
* Most systems do not support Hindi or Hinglish queries.

This project addresses these limitations through a custom-built finance corpus, embedding fine-tuning, LLM fine-tuning, and a retrieval-enhanced generation pipeline.

---

## System Architecture

The complete pipeline consists of four stages:

```
Data Collection
       ↓
Corpus Construction
       ↓
Embedding Fine-Tuning
       ↓
FAISS Vector Index
       ↓
QLoRA Fine-Tuned LLM
       ↓
Source-Aware RAG Pipeline
       ↓
Financial Question Answering
```

---

## Dataset Construction

A multi-source financial corpus was created from:

| Source                 | Description                                            |
| ---------------------- | ------------------------------------------------------ |
| Finance Books          | Principles of Finance, Warren Buffett Way, SEBI Guides |
| Investopedia           | Financial concepts and definitions                     |
| Financial News         | Yahoo Finance, Mint, Economic Times, Moneycontrol      |
| Indian Finance Sources | RBI Circulars, SEBI Guidelines, NSE/BSE FAQs           |
| Hugging Face Datasets  | FinQA, ConvFinQA, FiNLP                                |
| Financial Glossaries   | Domain-specific terminology                            |

### Corpus Statistics

* 12,127 financial documents
* 2.46 Million words
* 9,908 QA pairs
* 99.4 / 100 corpus quality score

---

## Source-Aware Chunking Strategy

Instead of applying a single chunk size to all sources, source-specific chunking policies were designed.

Examples:

| Source Type    | Chunk Size | Overlap  |
| -------------- | ---------- | -------- |
| Books          | 400        | 50       |
| Investopedia   | 400        | 50       |
| News           | 200        | 20       |
| Annual Reports | 600        | 80       |
| QA Pairs       | No Split   | No Split |

Semantic chunk merging was additionally applied using cosine similarity thresholds to preserve context.

---

## Embedding Fine-Tuning

### Base Model

```
all-MiniLM-L6-v2
```

### Training Objective

Contrastive Learning using:

* Positive pairs from related financial content
* Hard negatives from different finance domains
* Multiple Negatives Ranking Loss (MNR Loss)

### Benefits

The fine-tuned embeddings better understand finance-specific terminology such as:

* Repo Rate
* NAV
* LTCG
* EBITDA
* SIP
* ELSS

---

## Vector Database

FAISS (Facebook AI Similarity Search) was used for retrieval.

### Configuration

* Index Type: IndexFlatIP
* Similarity: Inner Product
* Metadata Filtering Supported
* Source-Aware Retrieval

### Indexed Chunks

```
32,372 financial chunks
```

---

## LLM Selection

Three models were evaluated:

| Model               | Parameters |
| ------------------- | ---------- |
| Mistral-7B-Instruct | 7B         |
| Gemma-2B-IT         | 2B         |
| Phi-2               | 2.7B       |

### Selected Model

**Gemma-2B-IT**

Reason:

* Lower latency
* Lower VRAM requirements
* Competitive performance
* Better deployment feasibility

---

## QLoRA Fine-Tuning

### Training Configuration

```yaml
Quantization: 4-bit NF4
LoRA Rank: 16
LoRA Alpha: 32
Dropout: 0.05
Optimizer: paged_adamw_8bit
Compute Type: bfloat16
```

### Training Data

* Financial QA pairs
* Financial books
* Investopedia articles
* Indian finance documents
* Financial news articles

---

## RAG Pipeline

The retrieval system follows:

```text
User Query
      ↓
Language Detection
      ↓
Source-Aware Query Routing
      ↓
FAISS Retrieval (Top-K)
      ↓
Context Construction
      ↓
Gemma-2B + LoRA
      ↓
Final Answer
```

### Smart Query Routing

Examples:

| Query Type      | Retrieval Sources         |
| --------------- | ------------------------- |
| RBI, SEBI, SIP  | Indian Finance + Glossary |
| Definitions     | Investopedia + Books      |
| Latest News     | News Corpus               |
| Company Metrics | Annual Reports            |

---

## Multilingual Support

Supported Languages:

* English
* Hindi
* Hinglish

Examples:

```
What is repo rate?
```

```
रेपो रेट क्या है?
```

```
Repo rate kya hota hai?
```

The system automatically responds in the user's query language.

---

## Technologies Used

### Machine Learning

* PyTorch
* Hugging Face Transformers
* Sentence Transformers
* PEFT
* TRL

### Retrieval

* FAISS
* LangChain

### Data Processing

* Pandas
* NumPy
* BeautifulSoup
* RSS Feed Processing

### Model Optimization

* QLoRA
* BitsAndBytes
* 4-bit Quantization

---

## Results

### Improvements Achieved

* Improved financial retrieval accuracy
* Reduced hallucinations through retrieval grounding
* Better handling of Indian finance concepts
* Multilingual financial question answering
* Efficient deployment using QLoRA

---

## Future Work

* Real-time stock market integration
* Hybrid Retrieval (FAISS + BM25)
* Cross-Encoder Re-ranking
* Larger LLMs (Mistral-7B, LLaMA-3)
* Multi-Agent Financial Reasoning
* Financial Table Understanding

---


