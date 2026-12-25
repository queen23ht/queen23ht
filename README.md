<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/queen23ht/queen23ht/main/assets/banner-dark.svg">
  <img alt="Trần Văn Quyến, software engineer working on AI and data" src="https://raw.githubusercontent.com/queen23ht/queen23ht/main/assets/banner-light.svg" width="100%">
</picture>

I build software around language models, images and data. My recent work is on retrieval systems that have to show where an answer came from.

## Featured project: [vietdoc-qa](https://github.com/queen23ht/vietdoc-qa)

Question answering over Vietnamese documents, with citations down to the article and clause. When a decree has been amended, it answers from the amended text and marks what changed.

<a href="https://github.com/queen23ht/vietdoc-qa"><img alt="vietdoc-qa answering a traffic-law question, with the cited clauses highlighted and an amended clause marked" src="https://raw.githubusercontent.com/queen23ht/vietdoc-qa/main/docs/images/van-ban-sua-doi.png" width="100%"></a>

- **Structure-aware retrieval.** Legal text is chunked by article and clause, then searched with BM25 and Vietnamese embeddings combined through rank fusion.
- **Amendment handling.** A parser reads the amending decree, rebuilds the current version of the original and reports any change it could not apply.
- **Evaluation built in.** A 45-question set and an LLM judge score pipeline variants against a fixed-chunk baseline.
- **Choices backed by measurement.** Reranking took 25 s at p95 on CPU, so it stays out of the default pipeline.

`Python` `FastAPI` `ChromaDB` `sentence-transformers` `Claude API` `React` `TypeScript`

## More projects

| Project | What it does | Built with |
|:--|:--|:--|
| [Document QA with RAG](https://github.com/queen23ht/Document-Question-Answering-with-RAG) | Answers questions about public companies and their stock from source documents | Gemini, Qdrant, FastAPI, Streamlit, Docker |
| [Fashion product classification](https://github.com/queen23ht/Fashion-Product-Analysis-Classification) | Sorts 7,152 product photos into six brand and garment classes; the smaller model reaches 89.5% test accuracy with under 1M parameters | PyTorch, MobileViT, Transformers |
| [License plate recognition](https://github.com/queen23ht/License-plate-recognition-using-YOLOv8) | Finds the plate in a photo, then reads the characters | YOLOv8, EasyOCR, OpenCV |
| [Traffic sign recognition](https://github.com/queen23ht/nhan-dien-bien-bao-VGG16) | Classifies 43 types of traffic sign with a VGG-style CNN | TensorFlow, Keras |
| [Finance data streaming](https://github.com/queen23ht/Realtime-Streaming-FinanceData-Pipeline) | Docker setup for streaming market data from Kafka through Spark into Cassandra | Kafka, Spark, Cassandra, Airflow |

## Tools I work with

| Area | Tools |
|:--|:--|
| **AI and ML** | PyTorch, TensorFlow, Transformers, YOLOv8, sentence-transformers, Claude API, Gemini API |
| **Data** | Spark, Kafka, Airflow, Cassandra, Qdrant, ChromaDB, pandas |
| **Applications** | Python, FastAPI, Streamlit, TypeScript, React, Docker |
