# BERT & BERTopic Spam Detection Pipeline (B.Sc. Thesis)

A machine learning and NLP pipeline combining a fine-tuned **BERT (`bert-base-uncased`)** classifier with **BERTopic** unsupervised topic modeling for spam and phishing email detection.

## Tech Stack
- **Deep Learning & NLP:** Python, PyTorch, Hugging Face Transformers, SentenceTransformers
- **Topic Modeling:** BERTopic, UMAP, HDBSCAN, c-TF-IDF
- **Deployment Architecture:** FastAPI REST Endpoint, Tiered Secure Email Gateway (SEG)

## Key Results (`SetFit/enron_spam` — 31,716 emails)
- **Accuracy:** 99.37% | **F1-Score:** 99.38% | **AUC-ROC:** 0.9998 | **MCC:** 0.9874
- Statistically significant improvement over classical ML baselines (Linear SVM, Random Forest, Multinomial NB) verified via McNemar's test ($p < 0.0001$).
- Extracted **20 latent semantic topics** grouped into 4 operational super-clusters.
- **Real-Time Inference:** ~14.2 ms latency per email on GPU via FastAPI.
