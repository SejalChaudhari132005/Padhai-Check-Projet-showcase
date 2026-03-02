# Padhai Check — AI Misinformation Detection Platform
### 🏆 Winner — Mumbai Hacks 2025 

An **AI-powered multi-agent misinformation detection platform** designed to help students verify academic rumors, exam-related claims, and viral misinformation while also supporting student wellbeing.
Built using an **Agentic AI Architecture** with specialized agents for ingestion, claim extraction, fact-checking, explainability, and mental health support.

## My Contributions (Team Lead)
> This was a **team hackathon project** where I served as the **Team Lead**, contributing to AI workflow design, backend implementation, and overall technical direction of the project.
- Led the team in identifying and addressing the **misinformation problem domain**, shaping the project vision and solution approach.
- Worked on **prompt engineering** for multiple AI agents within the agent orchestration pipeline.
- Contributed to designing the **Agent Orchestration Workflow** for structured claim verification.
- Implemented and refined the **Wellbeing Agent** to detect student stress and generate supportive responses.
- Assisted in backend development using **FastAPI**, integrating AI agents through API communication.
- Collaborated on **system architecture design**, technical decision-making, and real-time problem solving during hackathon development.

## System Architecture
<img width="600" height="900" alt="image" src="https://github.com/user-attachments/assets/86618db3-bfcc-4d54-8f3f-42f603561a90" />

**Project Demo Video:**  
👉 [Watch Demo](https://youtu.be/2bddln04Dyw?si=5XBuALlM3jPi8G2P)

**Hackathon Winning Moments**
<img width="600" height="400" alt="image (1)" src="https://github.com/user-attachments/assets/f23c87e1-5a94-4918-a3f1-80b0f883419e" />


---

## ⚙️ Tech Stack

### Frontend
- React 18
- TypeScript
- Vite
- Tailwind CSS
- Radix UI

### Backend
- Python 3.11+
- FastAPI
- Uvicorn
- Pydantic

### AI / LLM
- Google Gemini 2.5 Flash
- Multi-Agent AI System

### File Processing
- Tesseract OCR
- PyPDF2
- Pillow

---

## 🤖 Agentic AI Architecture

Instead of a single AI model, the system uses **7 specialized agents**:

| Agent | Responsibility |
|------|---------------|
| Wellbeing Agent | Detects student stress |
| Ingestion Agent | Cleans & prepares data |
| Claim Agent | Extracts factual claims |
| FactCheck Agent | Verifies information |
| Explainability Agent | Generates explanations |
| Trend Agent | Detects misinformation trends |
| Summarization Agent | Creates Hinglish output |

### Core Pattern
- Singleton Orchestrator
- Lazy Agent Loading
- Chain of Responsibility
- Shared LLM Client

---

## 🔄 Processing Pipeline
