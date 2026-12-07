# 🎬 Movie Recommendation System | NLP & Machine Learning

An end-to-end content-based movie recommendation system that leverages Natural Language Processing (NLP), TF-IDF vectorization, and cosine similarity to generate relevant movie recommendations.

The application integrates a machine learning recommendation engine with a FastAPI backend and an interactive Streamlit frontend, demonstrating the complete ML development lifecycle from data preprocessing to cloud deployment.

## 🚀 Live Demo

- **Web Application:** [Launch Movie Recommendation System](https://movierecommendation-hpcurqqmdav8f3jpx6jmtv.streamlit.app/)
- **Backend API:** [FastAPI Service](https://movie-recommendation-g446.onrender.com)
- **API Documentation:** [Swagger UI](https://movie-recommendation-g446.onrender.com/docs)

## Project Overview

The objective of this project is to develop and deploy a content-based recommendation system that identifies similar movies by analyzing textual movie metadata using Natural Language Processing techniques.

Unlike collaborative filtering approaches, this system generates recommendations based on movie content rather than historical user interactions.

The project demonstrates the practical integration of machine learning, software engineering, REST API development, and cloud-based application deployment.

## Key Features

- Content-based movie recommendations
- Natural Language Processing for textual feature extraction
- TF-IDF vectorization
- Cosine similarity-based movie ranking
- Precomputed and serialized machine learning artifacts
- RESTful API developed using FastAPI
- Interactive Streamlit user interface
- Cloud-based frontend and backend deployment
- Publicly accessible web application

## Machine Learning Methodology

### 1. Data Preprocessing

Movie metadata is processed and prepared for textual feature extraction.

### 2. Natural Language Processing and TF-IDF

Term Frequency–Inverse Document Frequency (TF-IDF) is used to transform textual movie information into numerical feature vectors.

TF-IDF assigns importance to words based on their frequency within individual documents and their relative rarity across the dataset.

### 3. Cosine Similarity

Cosine similarity measures the similarity between movie feature vectors.

Movies with higher similarity scores are ranked as more relevant recommendations.

### 4. Model Serialization

The processed dataset, TF-IDF vectorizer, feature matrix, and movie index mappings are serialized using Pickle to support efficient reuse during inference.

### 5. API Development

FastAPI serves the recommendation engine through REST API endpoints, separating the machine learning logic from the user interface.

### 6. Cloud Deployment

The FastAPI backend is deployed on Render, while the Streamlit frontend is hosted on Streamlit Community Cloud.

## System Architecture

```text
              User
                |
                v
       Streamlit Frontend
        Streamlit Cloud
                |
          HTTP Requests
                |
                v
         FastAPI Backend
          Render Cloud
                |
                v
    ML Recommendation Engine
                |
      +---------+---------+
      |                   |
 TF-IDF Features    Cosine Similarity
      |                   |
      +---------+---------+
                |
                v
       Ranked Movie Results
```

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3.11 |
| Machine Learning | Scikit-learn |
| Natural Language Processing | TF-IDF |
| Recommendation Algorithm | Cosine Similarity |
| Data Processing | Pandas, NumPy, SciPy |
| Backend | FastAPI, Uvicorn |
| Frontend | Streamlit |
| API Communication | HTTPX, Requests |
| Model Serialization | Pickle |
| Environment Management | Conda, pip |
| Version Control | Git, GitHub |
| Backend Deployment | Render |
| Frontend Deployment | Streamlit Community Cloud |

## Project Structure

```text
movie_recommendation/
│
├── app.py                  # Streamlit frontend
├── main.py                 # FastAPI backend
├── movies_metadata.csv     # Movie dataset
├── df.pkl                  # Processed movie data
├── indices.pkl             # Movie index mappings
├── tfidf.pkl               # TF-IDF vectorizer
├── tfidf_matrix.pkl        # Movie feature matrix
├── requirements.txt        # Python dependencies
├── .gitignore              # Git exclusion rules
└── README.md               # Project documentation
```

## Local Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Samra771/movie_recommendation.git
cd movie_recommendation
```

### 2. Create a Python Environment

Python 3.11 is recommended for compatibility with the pinned dependencies.

```bash
conda create -n movie_rec python=3.11 -y
conda activate movie_rec
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Start the FastAPI Backend

```bash
uvicorn main:app --reload
```

The local API documentation is available at:

```text
http://127.0.0.1:8000/docs
```

### 5. Start the Streamlit Frontend

Open a separate terminal, activate the Python environment, and run:

```bash
conda activate movie_rec
streamlit run app.py
```

Configure the frontend to use the local API address if testing the backend locally.

## Deployment

The application follows a decoupled frontend-backend architecture.

**Backend — Render**

- FastAPI REST API
- Machine learning inference
- Python 3.11 runtime
- Uvicorn application server

**Frontend — Streamlit Community Cloud**

- Interactive movie recommendation interface
- HTTP communication with the deployed backend
- Public application URL

The deployed backend may experience an initial startup delay when using a free cloud instance.

## Engineering Challenges and Solutions

During development and deployment, several practical engineering challenges were addressed:

- Resolving Python version incompatibilities with pinned machine learning dependencies.
- Managing isolated Python environments using Conda.
- Handling large dataset and serialized model files during GitHub uploads.
- Configuring consistent Python environments across local and cloud platforms.
- Troubleshooting dependency installation failures during cloud deployment.
- Investigating API request timeouts between the frontend and backend.
- Deploying and testing a complete machine learning application across independent cloud services.

## Future Improvements

- Implement semantic recommendations using transformer-based embeddings.
- Explore hybrid recommendation approaches.
- Introduce personalized user recommendations.
- Add automated API and integration testing.
- Implement Docker containerization.
- Establish CI/CD pipelines using GitHub Actions.
- Add recommendation quality and inference performance evaluation.
- Introduce caching, monitoring, and improved scalability.

## Author

**Samra Sana**

Machine Learning Researcher | PhD Researcher in Mathematics and Computer Science | AI & ML Engineering

Interested in developing practical, scalable machine learning solutions that bridge mathematical research and real-world industrial applications.

- [LinkedIn](https://www.linkedin.com/in/samra-sana-31aa10255)
- [GitHub](https://github.com/Samra771)

---

*This project demonstrates the practical application of Natural Language Processing, machine learning, REST API development, and cloud deployment within an end-to-end recommendation system.*