# 🔍 MapReduce Semantic Search Engine

A distributed search application that retrieves documents similar to an input query using the MapReduce paradigm on Hadoop. This project implements TF-IDF (Term Frequency-Inverse Document Frequency) calculations and Cosine Similarity to rank document relevance.

---

## 🚀 Overview

The system processes large-scale text datasets through a two-step MapReduce workflow:

1.  **Phase 1: Indexing & TF-IDF Extraction**
    - Identifies all topics and vocabulary across the document set.
    - Calculates the Inverse Document Frequency (IDF) for each word.
    - Generates a document-topic relationship mapping with TF-IDF weights.

2.  **Phase 2: Semantic Query Matching**
    - Processes a user query in real-time.
    - Converts the query into a TF-IDF vector using the pre-computed vocabulary and IDF.
    - Computes the inner product (Cosine Similarity) between the query vector and document vectors.
    - Ranks and retrieves the most similar documents.

---

## 🏗️ Architecture

```mermaid
graph TD
    A[Raw CSV Data] --> B[MapReduce Step 1: Indexer]
    B --> C[TF-IDF Index & Vocabulary]
    D[User Query] --> E[Flask App]
    E --> F[MapReduce Step 2: Search]
    C --> F
    F --> G[Ranked Search Results]
    G --> E
```

---

## 📁 Project Structure

```bash
├── app.py              # Flask Web interface
├── requirements.txt    # Python dependencies
├── .gitignore          # Git exclusion rules
├── data/               # Sample data and queries
│   ├── query.txt
│   └── reduced_records.csv
├── scripts/            # MapReduce Mapper and Reducer scripts
│   ├── step1_mapper.py
│   ├── step1_reducer.py
│   ├── step2_mapper.py
│   └── step2_reducer.py
└── templates/          # HTML designs
    ├── index.html
    └── result.html
```

---

## 🛠️ Tech Stack

- **Framework**: Flask
- **Distributed Computing**: Apache Hadoop (MapReduce)
- **Language**: Python 3.x
- **Storage**: HDFS (Hadoop Distributed File System)

---

## ⚙️ Installation & Setup

### 1. Prerequisites
- Python 3.8+
- Apache Hadoop (configured and running)
- HDFS access

### 2. Startup HDFS Environment
```bash
# Create input directory in HDFS
hadoop fs -mkdir /inputs/

# Upload the dataset to HDFS
hadoop fs -put data/reduced_records.csv /inputs/
```

### 3. Run the Indexer (Step 1)
```bash
hadoop jar /usr/local/hadoop/share/hadoop/tools/lib/hadoop-streaming.jar \
  -input /inputs/reduced_records.csv \
  -output /inputs/output1 \
  -mapper scripts/step1_mapper.py \
  -reducer scripts/step1_reducer.py \
  -file scripts/step1_mapper.py \
  -file scripts/step1_reducer.py
```

### 4. Launch the Search Engine
```bash
# Install Flask
pip install Flask

# Run the app
python app.py
```

---

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

---

## 📄 License
This project is licensed under the MIT License.
