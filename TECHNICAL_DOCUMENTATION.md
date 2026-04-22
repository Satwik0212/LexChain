# LexChain Technical Documentation

Welcome to the comprehensive technical documentation for **LexChain**, a state-of-the-art AI-powered contract analysis and verification platform.

## 1. Project Overview & Architecture

LexChain is designed to bridge the gap between complex legal documents and actionable insights. It leverages advanced Large Language Models (LLMs), rule-based legal logic, and blockchain technology to provide high-fidelity contract analysis and immutable proof of existence.

### High-Level System Architecture

The system follows a modern decoupled architecture:

```mermaid
graph TD
    %% Global Components
    Users["Users (Web Browser)"] 
    
    subgraph "Frontend Layer (React + Vite)"
        UI["UI Components (Tailwind CSS)"]
        State["State Management (React Context)"]
        API_Client["API Client (Services)"]
    end

    subgraph "Backend Layer (FastAPI)"
        BE_Auth["Auth Middleware (Firebase Admin)"]
        BE_Analysis["Analysis Engine (Rules + AI)"]
        BE_Blockchain["Blockchain Service (Web3.py)"]
        BE_Core["Core Infrastructure (Providers)"]
    end

    subgraph "External Ecosystem"
        Firebase_Auth["Firebase Auth"]
        Firestore["Firestore DB"]
        AI_Providers["AI: Google Gemini / Sarvam / Groq"]
        Polygon["Polygon (Blockchain)"]
    end

    %% Connections
    Users <--> UI
    UI <--> State
    State <--> API_Client
    API_Client <--> BE_Auth
    API_Client <--> BE_Analysis
    API_Client <--> BE_Blockchain
    
    BE_Auth <--> Firebase_Auth
    BE_Analysis <--> AI_Providers
    BE_Blockchain <--> Polygon
    
    %% Shared DB
    BE_Auth <--> Firestore
    BE_Analysis <--> Firestore
    BE_Blockchain <--> Firestore
```

---

## 2. Backend Deep Dive

The backend is built with **FastAPI** (Python 3.11), chosen for its high performance, asynchronous capabilities, and native support for type hinting.

### 2.1 Authentication Module (`app/auth`)
- **Mechanism**: Relies on Firebase Authentication.
- **Workflow**:
    1. Frontend logs in via Firebase SDK.
    2. Frontend sends a `Bearer` token (ID Token) with every API request.
    3. Backend's `verify_token` middleware validates the token using the `firebase-admin` SDK.
    4. Upon validation, the user's profile is retrieved/synced with **Firestore**.

### 2.2 Analysis Module (`app/analysis`)
This is the core "intelligence" of the platform. It operates in multiple stages:

1.  **Text Extraction** (`text_extractor.py`):
    - **PDF**: Uses `pdfplumber` for high-fidelity layout preservation and text extraction.
    - **DOCX**: Uses `python-docx` to parse structured paragraphs and tables.
2.  **Clause Segmentation** (`clause_segmenter.py`): Splits the extracted text into individual clauses based on common legal markers and formatting.
3.  **Rule Engine** (`rules/`): A sophisticated 7-layer analysis system implemented in `engine.py`:
    - **Layer 1: Structural**: Checks for fundamental sections like "Parties", "Scope", and "Definitions".
    - **Layer 2: Termination**: Identifies "termination for convenience" and notice period imbalances.
    - **Layer 3: Liability & Indemnity**: Detects uncapped liabilities and lopsided indemnification clauses.
    - **Layer 4: Employment**: Analyzes "Non-Compete" and "Notice Period" specific to labor law.
    - **Layer 5: IP & Confidentiality**: Ensures clarity on ownership and confidentiality durations.
    - **Layer 6: Dispute Resolution**: Evaluates "Governing Law" (defaulting to Indian Law) and "Arbitration" clauses.
    - **Layer 7: Fairness**: A symbolic layer that aggregates imbalance scores to detect predatory contracts.
4.  **Scoring & Assessment** (`scoring.py`): Aggregates results from all layers to generate a normalized Risk Score (0-100) and specific actionable flags.
5.  **AI Orchestration** (`ai_summary.py`, `ai_deep_analysis.py`):

    - Integrates with **Google Gemini 2.0 Flash** for rapid summarization and deep technical analysis.
    - Supports **Sarvam AI** for high-reasoning tasks related to Indian legal context.
    - Uses **OpenRouter/Groq** as redundant providers for maximum uptime.

### 2.3 Blockchain Module (`app/blockchain`)
Provides immutable evidence that a contract existed in a specific state at a specific time.

- **Hashing** (`hashing.py`): Generates a `SHA-256` hash of the document content.
- **On-Chain Storage**:
    - **Network**: Polygon (Amoy Testnet).
    - **Smart Contract**: A custom Solidity contract that maps document hashes to timestamps and submitter addresses.
- **Web3 Integration**: Uses `Web3.py` for transaction signing and network communication.

---

## 3. Frontend Deep Dive

The frontend is a reactive single-page application (SPA) built with **React** and **Vite**.

### 3.1 Core Technologies
- **Styling**: Tailwind CSS for a modern, responsive, and "glassmorphic" design.
- **Icons**: Lucide-react for consistent visual language.
- **Animations**: Framer Motion for smooth transitions and interactive micro-animations.

### 3.2 Key Pages & Features
- **Dashboard**: Overview of recent scans, risk trends, and quick actions.
- **Upload View**: Drag-and-drop interface for document ingestion with real-time status updates.
- **Analysis View**: An interactive interface showing:
    - Overall Risk Score (Gauge chart).
    - AI-generated summary.
    - Categorized risk flags with detailed "Smart Advisory" labels.
- **Blockchain Proof**: Verification page to view the on-chain status and transaction hash of a signed contract.

---

## 4. AI & Infrastructure

### 4.1 Multi-Model Provider Strategy
LexChain implements a resilient AI layer via a provider pattern:
- **Google Gemini**: Primary model for multimodal reasoning and large context handling.
- **Sarvam AI**: Specialized in Indian nuances and high-detail reasoning.
- **OpenRouter**: Gateway to industry models like Llama 3, Claude, etc.

### 4.2 Data Persistence
- **Firestore**: Used as a primary NoSQL database for:
    - User profiles and preferences.
    - Contract metadata (filename, hash, risk score).
    - Historical analysis results and chat logs.

---

## 5. Security & Privacy

- **Data Privacy**: Documents are processed in-memory. Analysis results are stored, but raw document files are not persistently stored on the application server unless explicitly requested for "Drafts".
- **API Security**: All endpoints are protected by JWT authentication.
- **Blockchain Security**: Private keys are managed securely on the backend via environment variables (never exposed to the frontend).

---

## 6. Setup & Verification

Detailed setup instructions can be found in the [README.md](README.md). 

### Key Verification Steps
To verify a new installation:
1.  Run `backend/run_server.py`.
2.  Access `/docs` for the interactive Swagger UI.
3.  Execute the `/debug/gemini-test` endpoint to verify AI provider connectivity.
4.  Check the `/health` endpoint for subsystem status (Blockchain, AI, DB).
