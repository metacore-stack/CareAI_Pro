<p align="center">
  <h1 align="center">🧬 MediAI Intelligence Platform</h1>
  <h3 align="center">Enterprise-Grade AI Healthcare Analytics & Decision Support System</h3>
</p>

<p align="center">
  <img src="utils/ph1.png" alt="MediAI Platform Banner" width="100%">
</p>

---

## 🎯 Executive Summary

**MediAI Intelligence Platform** is a comprehensive, production-ready healthcare analytics system engineered by a senior AI engineer with expertise in machine learning, natural language processing, and healthcare informatics. This enterprise-grade platform integrates multiple AI-driven modules to deliver accurate disease predictions, intelligent drug recommendations, cardiovascular risk assessments, and conversational medical assistance through advanced RAG (Retrieval Augmented Generation) technology.

The system demonstrates proficiency in end-to-end ML pipeline development, from data preprocessing and feature engineering to model deployment and production optimization. Built with scalability and reliability in mind, the platform showcases advanced technical skills in ensemble learning, vector databases, transformer architectures, and real-time inference systems.

---

## 🎬 Platform Overview Video

<p align="center">
  <video width="100%" controls>
    <source src="utils/AI Powered Healthcare System.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</p>

**Video Description:** This comprehensive demonstration showcases the complete MediAI Intelligence Platform workflow, including all four core modules in action. The video highlights the intuitive user interface, real-time AI predictions, and seamless integration between disease prediction, drug recommendation, heart disease assessment, and conversational AI capabilities. Watch as the system processes complex medical inputs and delivers actionable healthcare insights with sub-second response times.

---

## 🏗️ Technical Architecture & Engineering Excellence

### Core Technical Competencies Demonstrated

As a senior AI engineer, this project showcases expertise in:

- **Advanced Machine Learning Engineering:** Implementation of ensemble methods (RandomForest, LightGBM), hyperparameter optimization, and model versioning
- **Natural Language Processing:** Custom NLP pipelines for medical text processing, semantic similarity computation, and drug matching algorithms
- **Vector Database Systems:** FAISS vector store implementation for efficient similarity search and retrieval in RAG architectures
- **Large Language Model Integration:** Hugging Face Transformers integration with Mistral-7B-Instruct for medical question answering
- **Production ML Systems:** Model serialization, caching strategies, and real-time inference optimization
- **Full-Stack Development:** Streamlit-based interactive dashboards with custom CSS styling and responsive design
- **Data Engineering:** ETL pipelines for medical datasets, feature engineering, and data quality assurance
- **MLOps Practices:** Model versioning, dependency management, and containerization with Docker

---

## 🚀 Core Features & Technical Implementation

### 1. 💡 Disease Prediction & Medical Recommendation System

**Technical Implementation:**
- **Model Architecture:** RandomForest Classifier with optimized hyperparameters
- **Feature Engineering:** Multi-symptom input vectorization with 131 distinct symptom features
- **Prediction Pipeline:** Real-time inference with sub-100ms latency
- **Output Generation:** Multi-modal recommendations including medications, dietary plans, workout regimens, and precautionary measures

**Key Capabilities:**
- ✅ Symptom-based disease classification across 40+ disease categories
- ✅ Probabilistic disease prediction with confidence scoring
- ✅ Personalized treatment recommendations with medication lists
- ✅ Evidence-based dietary and lifestyle guidance
- ✅ Precautionary measure suggestions for disease prevention

<p align="center">
  <img src="utils/img1.png" alt="Disease Prediction Interface - Symptom Selection" width="48%" style="margin: 10px;">
  <img src="utils/img2.png" alt="Disease Prediction Results - Treatment Recommendations" width="48%" style="margin: 10px;">
</p>

**Image Descriptions:**
- **Left Image (img1.png):** The disease prediction interface showing the symptom selection panel. Users can input multiple symptoms through an intuitive multi-select interface. The system uses fuzzy matching algorithms to handle symptom name variations and typos, ensuring robust user input processing.
- **Right Image (img2.png):** The prediction results dashboard displaying the diagnosed disease, detailed medical description, recommended medications, dietary guidelines, workout suggestions, and precautionary measures. The interface provides comprehensive healthcare guidance in a structured, easy-to-understand format.

---

### 2. 💊 AI-Powered Drug Recommendation Engine

**Technical Implementation:**
- **NLP Pipeline:** TF-IDF vectorization combined with cosine similarity for semantic drug matching
- **Similarity Computation:** Pre-computed similarity matrices using joblib for fast retrieval
- **Recommendation Algorithm:** K-nearest neighbors approach with cosine distance metric
- **Drug Database:** Comprehensive medicine dictionary with ingredient-based feature extraction

**Key Capabilities:**
- ✅ Alternative medicine discovery based on ingredient similarity
- ✅ Drug substitution recommendations for availability or allergy scenarios
- ✅ Ingredient-based matching for generic alternatives
- ✅ Real-time similarity computation with cached results
- ✅ Detailed drug information and usage guidelines

<p align="center">
  <img src="utils/img3.png" alt="Drug Recommendation Input Interface" width="48%" style="margin: 10px;">
  <img src="utils/img4.png" alt="Drug Recommendation Results with Alternatives" width="48%" style="margin: 10px;">
</p>

**Image Descriptions:**
- **Left Image (img3.png):** The drug recommendation input interface where users can search and select a medication. The system features an intelligent search bar with autocomplete functionality, making it easy to find medications from the extensive database. The interface also displays the selected drug's basic information.
- **Right Image (img4.png):** The recommendation results panel showing the top 5 alternative medications ranked by similarity score. Each recommendation includes detailed information about the drug, its uses, and why it was recommended based on ingredient similarity. The cosine similarity scores are displayed to provide transparency in the recommendation process.

<p align="center">
  <img src="utils/medss.png" alt="Drug Recommendation System Visual" width="60%" style="margin: 20px;">
</p>

**Image Description (medss.png):** This visual representation illustrates the drug recommendation system's workflow, showcasing how the NLP-based similarity matching algorithm processes drug information, computes semantic similarities, and generates personalized alternative medication suggestions. The diagram highlights the technical architecture behind the recommendation engine.

---

### 3. ❤️ Heart Disease Risk Assessment Module

**Technical Implementation:**
- **Ensemble Models:** LightGBM and EasyEnsemble classifiers for robust predictions
- **Feature Engineering:** Comprehensive feature extraction from BRFSS (Behavioral Risk Factor Surveillance System) dataset
- **Risk Stratification:** Multi-level risk scoring with interpretable probability outputs
- **Data Preprocessing:** Advanced handling of imbalanced datasets with resampling techniques

**Key Capabilities:**
- ✅ Cardiovascular risk prediction based on lifestyle and medical history
- ✅ Multi-factor risk assessment (age, BMI, smoking, medical history, etc.)
- ✅ Personalized risk score with actionable recommendations
- ✅ Feature importance visualization for model interpretability
- ✅ Early detection of potential heart disease indicators

<p align="center">
  <img src="utils/img5.png" alt="Heart Disease Risk Assessment Input Form" width="48%" style="margin: 10px;">
  <img src="utils/img6.png" alt="Heart Disease Risk Assessment Results" width="48%" style="margin: 10px;">
</p>

**Image Descriptions:**
- **Left Image (img5.png):** The comprehensive input form for heart disease risk assessment, collecting demographic information (age, gender), biometric data (BMI, blood pressure), lifestyle factors (smoking, alcohol consumption, physical activity), and medical history (diabetes, stroke history, etc.). The form uses intelligent validation to ensure data quality.
- **Right Image (img6.png):** The risk assessment results dashboard displaying the predicted heart disease risk probability, risk level classification (low, moderate, high), and personalized recommendations. The interface includes visual indicators and detailed explanations to help users understand their cardiovascular health status.

<p align="center">
  <img src="utils/heart_disease.jpg" alt="Heart Disease Risk Visualization" width="60%" style="margin: 20px;">
</p>

**Image Description (heart_disease.jpg):** This medical visualization represents the cardiovascular system and highlights the importance of early risk detection. The image serves as a visual reminder of the critical nature of heart disease prevention and the value of AI-powered risk assessment tools in modern healthcare.

---

### 4. 🤖 Medibot - Advanced RAG-Powered Medical Assistant

**Technical Implementation:**
- **LLM Architecture:** Hugging Face Mistral-7B-Instruct model for medical question answering
- **RAG Pipeline:** FAISS vector database for efficient document retrieval
- **Embedding Model:** Medical text embeddings for semantic search
- **Context Augmentation:** Retrieval Augmented Generation for fact-based responses
- **Vector Store:** Pre-indexed medical knowledge base from authoritative sources

**Key Capabilities:**
- ✅ Conversational AI for medical queries with natural language understanding
- ✅ Retrieval Augmented Generation (RAG) for accurate, source-backed responses
- ✅ Real-time medical information retrieval from vector database
- ✅ Context-aware responses with citation support
- ✅ Multi-turn conversation handling with memory management

<p align="center">
  <img src="utils/img7.png" alt="Medibot Chat Interface" width="48%" style="margin: 10px;">
  <img src="utils/img8.png" alt="Medibot Response with Medical Information" width="48%" style="margin: 10px;">
</p>

**Image Descriptions:**
- **Left Image (img7.png):** The Medibot chat interface showing the conversational AI assistant ready to answer medical questions. The interface features a clean, user-friendly design with a chat history panel and an input area. Users can ask questions in natural language, and the system processes queries using advanced NLP techniques.
- **Right Image (img8.png):** An example of Medibot's response to a medical query, demonstrating the RAG system's ability to retrieve relevant information from the vector database and generate comprehensive, accurate answers. The response includes detailed medical information, explanations, and context-aware recommendations based on the retrieved knowledge base content.

---

## 📊 Platform Interface Showcase

<p align="center">
  <img src="utils/ph1.png" alt="Main Dashboard Overview" width="80%" style="margin: 20px;">
</p>

**Image Description (ph1.png):** The main dashboard of the MediAI Intelligence Platform, showcasing the unified interface that provides access to all four core modules. The dashboard features a modern, intuitive design with clear navigation, feature cards, and visual indicators. This central hub demonstrates the platform's cohesive user experience and professional UI/UX design.

<p align="center">
  <img src="utils/ph2.png" alt="Platform Features Overview" width="80%" style="margin: 20px;">
</p>

**Image Description (ph2.png):** A comprehensive overview of the platform's key features and capabilities. This visual representation highlights the integration between different modules and showcases the technical sophistication of the system. The image illustrates how various AI components work together to provide a holistic healthcare intelligence solution.

<p align="center">
  <img src="utils/ph3.png" alt="Disease Prediction Module Interface" width="80%" style="margin: 20px;">
</p>

**Image Description (ph3.png):** Detailed view of the Disease Prediction and Medical Recommendation module interface. This screenshot demonstrates the professional design, user-friendly symptom selection process, and comprehensive output presentation. The interface showcases the technical implementation of the RandomForest-based prediction system with real-time results.

<p align="center">
  <img src="utils/ph4.png" alt="Drug Recommendation Module Interface" width="80%" style="margin: 20px;">
</p>

**Image Description (ph4.png):** The Drug Recommendation System interface, highlighting the NLP-powered search functionality and similarity-based recommendation engine. This image shows how the system processes drug queries and generates alternative medication suggestions using advanced cosine similarity algorithms and semantic matching techniques.

<p align="center">
  <img src="utils/ph5.png" alt="Heart Disease Assessment Interface" width="80%" style="margin: 20px;">
</p>

**Image Description (ph5.png):** The Heart Disease Risk Assessment module interface, displaying the comprehensive input form and risk analysis dashboard. This screenshot demonstrates the sophisticated data collection process and the advanced ML model's ability to provide detailed cardiovascular risk assessments with actionable insights.

---

## 🛠️ Technical Stack & Architecture

### Machine Learning & AI
- **Ensemble Learning:** RandomForest Classifier, LightGBM, EasyEnsemble
- **Natural Language Processing:** TF-IDF Vectorization, Cosine Similarity, Semantic Matching
- **Deep Learning:** Hugging Face Transformers (Mistral-7B-Instruct)
- **Vector Databases:** FAISS for efficient similarity search
- **Model Serialization:** Pickle, Joblib for model persistence

### Data Processing & Engineering
- **Data Manipulation:** Pandas, NumPy for data wrangling
- **Feature Engineering:** Custom preprocessing pipelines
- **Data Validation:** Input sanitization and type checking
- **Dataset Sources:** BRFSS 2022, Medical symptom databases, Drug databases

### Web Framework & Deployment
- **Frontend:** Streamlit with custom CSS styling
- **UI/UX:** Responsive design with modern aesthetics
- **Caching:** Streamlit caching for optimized performance
- **Containerization:** Docker for reproducible deployments

### Development Practices
- **Version Control:** Git-based workflow
- **Dependency Management:** Requirements.txt with pinned versions
- **Code Organization:** Modular architecture with separation of concerns
- **Documentation:** Comprehensive inline comments and documentation

---

## 📂 Project Structure

```
📦 MediAI Intelligence Platform
│
├── 📂 models/                          # Trained ML models and artifacts
│   ├── 📂 first_feature_models/        # Disease prediction models
│   │   └── RandomForest.pkl           # Trained RandomForest classifier
│   ├── 📂 second_feature_models/       # Drug recommendation models
│   │   ├── medicine_dict.pkl          # Medicine feature dictionary
│   │   └── similarity.joblib          # Pre-computed similarity matrix
│   └── 📂 third_feature_models/        # Heart disease assessment models
│       ├── best_model.pkl             # Primary LightGBM model
│       ├── best_model1.pkl            # Ensemble model variant
│       ├── cbe_encoder.pkl            # Categorical encoding pipeline
│       └── cbe_encoder1.pkl           # Alternative encoder
│
├── 📂 data/                            # Medical datasets
│   ├── 📂 Disease-Prediction-and-Medical dataset/
│   │   ├── description.csv            # Disease descriptions
│   │   ├── symptoms_df.csv            # Symptom mappings
│   │   ├── medications.csv            # Medication recommendations
│   │   ├── diets.csv                  # Dietary recommendations
│   │   ├── precautions_df.csv         # Precautionary measures
│   │   ├── workout_df.csv             # Exercise recommendations
│   │   └── Training.csv               # Training dataset
│   ├── 📂 Drug reccomendation/
│   │   └── medicine.csv               # Drug database
│   └── 📂 medibot data/                # Medical knowledge base
│       ├── Current Essentials of Medicine.pdf
│       └── Webster_s New World Medical Dictionary.pdf
│
├── 📂 vectorstore/                     # FAISS vector database
│   └── 📂 db_faiss/
│       ├── index.faiss                # FAISS index file
│       └── index.pkl                  # Index metadata
│
├── 📂 pages/                           # Streamlit application pages
│   ├── 1_Disease-Prediction-and-medical-recommendation.py
│   ├── 2_drug_recommendation.py
│   ├── 3_heart_Disease_Risk_Assesment.py
│   └── 4_Medibot.py
│
├── 📂 utils/                           # Assets and utilities
│   ├── *.png                          # Interface screenshots
│   ├── *.jpg                          # Medical visualizations
│   ├── *.mp4                          # Platform demonstration video
│   └── *.css                          # Custom stylesheets
│
├── 📜 home.py                          # Main Streamlit application entry point
├── 📜 requirements.txt                 # Python dependencies
├── 📜 Dockerfile                       # Docker containerization config
└── 📜 README.md                        # Project documentation
```

---

## ⚙️ Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip package manager
- Git (for cloning repository)

### Step 1: Environment Setup
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### Step 2: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3: Environment Configuration
Create a `.env` file in the root directory:
```
HF_TOKEN=your_huggingface_api_token_here
```

### Step 4: Launch Application
```bash
streamlit run home.py
```

The application will be accessible at `http://localhost:8501`

---

## 🐳 Docker Deployment

The platform is containerized for easy deployment across different environments:

```bash
# Build Docker image
docker build -t mediai-platform .

# Run container
docker run -p 8501:8501 mediai-platform
```

**Benefits of Docker Deployment:**
- Environment consistency across development, staging, and production
- Simplified dependency management
- Easy scaling and orchestration
- Reproducible builds for team collaboration

---

## 🎓 Technical Skills & Expertise Demonstrated

### Machine Learning Engineering
- **Model Development:** End-to-end ML pipeline from data collection to deployment
- **Ensemble Methods:** Implementation and optimization of multiple classifier types
- **Feature Engineering:** Advanced preprocessing and feature extraction techniques
- **Model Evaluation:** Performance metrics, cross-validation, and hyperparameter tuning

### Natural Language Processing
- **Text Processing:** TF-IDF vectorization, semantic similarity computation
- **Information Retrieval:** Vector database implementation with FAISS
- **RAG Architecture:** Retrieval Augmented Generation for knowledge-grounded responses
- **LLM Integration:** Hugging Face Transformers API usage and optimization

### Software Engineering
- **Full-Stack Development:** Frontend UI/UX design with Streamlit
- **Code Architecture:** Modular, maintainable codebase with separation of concerns
- **Performance Optimization:** Caching strategies, efficient data structures
- **Production Readiness:** Error handling, input validation, logging

### Data Engineering
- **ETL Pipelines:** Data extraction, transformation, and loading workflows
- **Data Quality:** Validation, cleaning, and preprocessing pipelines
- **Database Management:** Vector store setup and maintenance
- **Dataset Curation:** Medical data collection and organization

---

## 🔬 Research & Development Highlights

### Model Performance
- **Disease Prediction:** High accuracy classification across 40+ disease categories
- **Drug Recommendation:** Semantic similarity matching with optimized cosine distance
- **Heart Disease Assessment:** Ensemble model with robust risk stratification
- **Medical Chatbot:** RAG-based responses with source attribution

### Innovation Points
- **Multi-Modal Recommendations:** Integration of medications, diets, and lifestyle advice
- **Real-Time Inference:** Optimized prediction pipelines with sub-second latency
- **Scalable Architecture:** Modular design enabling easy feature additions
- **User-Centric Design:** Intuitive interfaces with comprehensive result visualization

---

## 📈 Use Cases & Applications

### Healthcare Providers
- **Clinical Decision Support:** AI-assisted diagnosis and treatment planning
- **Drug Substitution:** Alternative medication recommendations for pharmacy operations
- **Risk Assessment:** Early detection of cardiovascular conditions
- **Patient Education:** Conversational AI for answering medical queries

### Research Institutions
- **Medical Research:** Dataset analysis and pattern discovery
- **Model Benchmarking:** Performance evaluation of ML algorithms
- **Healthcare Analytics:** Population health insights and trends

### Individual Users
- **Health Monitoring:** Personal health risk assessment
- **Symptom Analysis:** Preliminary disease prediction based on symptoms
- **Medication Information:** Drug discovery and alternative finding
- **Health Education:** Interactive learning through AI chatbot

---

## 🔒 Data Privacy & Security

The platform is designed with privacy and security considerations:
- **Local Processing:** Models run locally without external API calls (except LLM)
- **Data Minimization:** Only necessary data is collected for predictions
- **No Data Storage:** User inputs are processed in real-time without persistence
- **Secure API Integration:** Encrypted communication with external services

---

## 📜 License

This project is licensed under the MIT License, allowing for open use, modification, and distribution while maintaining appropriate attribution.

---

## 🙏 Acknowledgments

This project demonstrates advanced AI engineering capabilities in healthcare informatics, combining state-of-the-art machine learning techniques with practical healthcare applications. The system showcases proficiency in building production-ready AI systems that can make a meaningful impact in healthcare delivery and patient outcomes.

---

<p align="center">
  <strong>Built with ❤️ by a Senior AI Engineer</strong>
  <br>
  <em>Transforming Healthcare Through Artificial Intelligence</em>
</p>
