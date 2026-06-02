# Comment Category Prediction Challenge

This repository contains a machine learning and Natural Language Processing (NLP) solution designed to analyze and predict the categorization of user-generated content within an online discussion platform. The system processes short textual entries alongside their corresponding metadata to uncover patterns that determine how a comment is routed or classified by automated moderation and processing systems.

---

## 🚀 Tech Stack

- **Language:** Python
- **Libraries:** Scikit-learn, LightGBM/XGBoost, Pandas, NumPy
- **NLP & Text Processing:** NLTK, TfidfVectorizer / Embeddings

---

## 📊 Dataset & Feature Architecture

The project utilizes a multimodal dataset containing text data combined with rich tabular tracking features to build a highly accurate predictive classification model:

- **Textual Content:** The raw short textual entries submitted by users to the online discussion system.
- **Engagement Signals:** Historical interaction feedback and metadata tracking how other users engage with the submitted comment.
- **System Metadata:** Symbolic expressions, topic reference indicators, and automated internal system signals generated during submission.

---

## ⚙️ Project Pipeline & Modeling Workflow

### 1. Text Feature Extraction (NLP)
- Cleaned and preprocessed unstructured text strings (tokenization, stop-word removal, and lemmatization).
- Implemented text vectorization strategies to transform raw comment content into dense numerical vectors for modeling.

### 2. Multimodal Feature Engineering
- Processed numerical and categorical tabular data fields including engagement signals and internal system codes.
- Engineered interaction features to map relationships between user engagement patterns and automated component flags.

### 3. Model Training & Evaluation
- Built and tuned classification models optimized to handle highly distinct textual and tabular feature combinations.
- Implemented robust validation strategies to test predictive performance across categorical comment boundaries.

---

