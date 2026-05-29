# CuraLink AI 🧬

**CuraLink AI** is an advanced Medical Research Aggregator and Reasoning Engine designed for healthcare professionals and researchers. It bridges the gap between massive medical databases and patient-specific needs using Retrieval-Augmented Generation (RAG).

---

## 🚀 Key Features

- **Context-Aware Medical Reasoning**: Automatically adapts search queries and responses based on patient profiles (Condition, Location, Demographics).
- **Multi-Source Research Retrieval**:
  - **PubMed**: Fetches the latest peer-reviewed academic publications.
  - **OpenAlex**: Aggregates global scholarly works and citation data.
  - **ClinicalTrials.gov**: Identifies active, recruiting, and completed clinical trials worldwide.
- **AI-Driven Query Expansion**: Uses LLMs (Mistral-7B/Phi-3) to transform simple user questions into professional medical search strings.
- **Structured Research Reports**: Generates empathetic, source-backed summaries with direct links to original papers and trials.
- **Premium Interface**: A modern, high-performance web interface built with Glassmorphism principles and dynamic animations.

---

## 🛠️ Technology Stack

### Backend
- **Node.js & Express**: High-performance API layer.
- **MongoDB & Mongoose**: Secure data persistence for users and chat history.
- **Hugging Face API**: Powering medical reasoning with state-of-the-art LLMs.
- **JWT Authentication**: Secure user sessions and data privacy.

### Frontend
- **React (Vite)**: Lightning-fast, modern UI framework.
- **Framer Motion**: Smooth, cinematic UI transitions and micro-interactions.
- **Lucide Icons**: Clean, professional iconography.
- **Axios**: Robust API communication with interceptors for auth.

---

## ⚙️ Setup & Installation

### Prerequisites
- Node.js (v18+)
- MongoDB Atlas account or local MongoDB instance
- Hugging Face API Token

### Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file and configure the following:
   ```env
   MONGODB_URI=your_mongodb_connection_string
   PORT=5000
   HF_TOKEN=your_huggingface_token
   MODEL_URL=https://api-inference.huggingface.co/models/mistralai/Mistral-7B-Instruct-v0.2
   JWT_SECRET=your_random_secret_string
   ```
4. Start the server:
   ```bash
   npm start
   ```

### Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

---

## 🐳 Docker Deployment

Build and run the entire stack (Backend + Frontend) in a single container:

```bash
docker build -t curalink-ai .
docker run -p 5000:5000 --env-file ./backend/.env curalink-ai
```

Access the application at `http://localhost:5000`.

---

## ⚖️ Medical Disclaimer
*CuraLink AI is a research tool designed to assist in finding medical literature. It does not provide medical advice, diagnosis, or treatment. Always seek the advice of your physician or other qualified health provider with any questions you may have regarding a medical condition.*
