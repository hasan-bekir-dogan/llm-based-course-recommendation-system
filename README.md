# LLM-Based Course Recommendation System (CSAS)

AI-powered system that generates personalized university course recommendations using RAG (Retrieval-Augmented Generation) and LLM reasoning.

This project was developed as part of a team project at TUM.
This repository presents the architecture, system design, and my backend-focused contributions.

## 🚀 What This Project Does
- Transforms vague user input into structured academic queries
- Retrieves relevant courses using vector search (Pinecone)
- Applies constraints like prerequisites, difficulty, and preferences
- Uses an LLM (Gemini/OpenAI) to generate explainable recommendations
- Returns structured JSON results for frontend consumption


## 🧠 System Architecture
Layered backend architecture designed for scalability and maintainability:
- Controller → handles HTTP requests (REST)
- Service → business logic & orchestration
- Repository → database access (PostgreSQL via JPA)
- Client Layer → external integrations (LLM, Pinecone)
- DTO Layer → clean request/response contracts


## ⚙️ AI Pipeline (RAG + LLM)
1.	User submits preferences
2.	Input is validated and structured
3.	Query is rewritten using LLM
4.	Vector embeddings generated (Pinecone)
5.	Relevant courses retrieved
6.	Reranking applied (semantic + constraints)
7.	LLM generates final recommendations (JSON)


## 🧩 Key Features
- RAG-based recommendation system
- LLM-powered chatbot for academic guidance
- Dynamic Mermaid diagrams for course visualization
- Achievement system (AI-generated badges based on user behavior)
- Secure backend (validation + input sanitization)


## 🛠 Tech Stack
#### Backend
- Java 17
- Spring Boot
- Spring Security
- Spring Data JPA

#### AI & Retrieval
- Google Gemini API (LLM)
- OpenAI API (LLM)
- Pinecone (vector database)

#### Storage & Search
- PostgreSQL
- Hibernate / JPA

#### Infrastructure & Tooling
- Maven
- REST APIs
- JSON schema–driven prompting
- Scheduler-based background jobs
- Docker & Docker Compose


## 👨‍💻 My Contribution
Acted as technical lead for the backend and AI integration, responsible for system design and implementation direction.
- Designed and implemented the end-to-end backend architecture (Spring Boot, layered design)
- Led AI integration pipeline (RAG flow, LLM orchestration, vector search)
- Defined system structure and ensured clean separation of concerns across components
- Reviewed and validated backend code before integration to maintain quality and consistency
- Coordinated backend development to ensure alignment with frontend and data components


## 📊 System Flow (Simplified)
User → Backend → Vector Search → LLM → JSON Response → Frontend


## 🔗 Original Team Repository
This is a team project.
#### Original repository:
👉 https://github.com/hasan-bekir-dogan/course-selection-assistance-system

📌 Notes
- AI outputs are treated as assistive, not authoritative
- System is designed to support multiple LLM providers
- Architecture is built for scalability and extensibility