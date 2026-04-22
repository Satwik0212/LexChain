# LexChain System Architecture

This document describes the high-level architecture of the LexChain platform, from user login to the core features and data persistence.

## Architecture Overview

LexChain is built using a modern decoupled architecture:
- **Frontend**: React application built with Vite and Tailwind CSS.
- **Backend**: FastAPI (Python) service handling business logic, AI interactions, and blockchain operations.
- **External Services**: Firebase for Authentication and Firestore for data persistence.

## System Flowchart

```mermaid
graph TD
    %% User Entry
    UA["User Actor"] --> FE_Login["Frontend: Login Page"]
    
    %% Authentication Flow
    FE_Login -- "1. Auth Request" --> FB_Auth["Firebase Authentication"]
    FB_Auth -- "2. ID Token" --> FE_Login
    FE_Login -- "3. Bearer Token" --> BE_Auth["Backend: /auth (FastAPI)"]
    BE_Auth -- "4. Verify Token" --> FB_Admin["Firebase Admin SDK"]
    FB_Admin -- "5. User Profile" --> FS_DB[("Firestore DB")]
    BE_Auth -- "6. Login Success" --> Dashboard["Frontend: Dashboard"]

    %% Contract Analysis Flow
    Dashboard -- "Upload Contract" --> FE_Analyze["Frontend: Analysis Page"]
    FE_Analyze -- "1. Post File" --> BE_Analyze["Backend: /analysis/analyze"]
    BE_Analyze -- "2. Extract Text" --> FE_Analyze
    FE_Analyze -- "3. Evaluate Text" --> BE_Evaluate["Backend: /analysis/evaluate"]
    BE_Evaluate -- "4. Run Rule Engine" --> Rule_Engine["Layered Analysis Rules"]
    Rule_Engine -- "5. Risk Score & Flags" --> BE_Evaluate
    BE_Evaluate -- "6. Analysis Results" --> FE_Results["Frontend: Results View"]

    %% AI Interaction Flow
    FE_Results -- "Get AI Summary" --> BE_Summary["Backend: /analysis/summary"]
    BE_Summary -- "AI Prompt" --> Gemini_AI["Google Gemini / Groq"]
    Gemini_AI -- "Generated Summary" --> BE_Summary
    BE_Summary -- "Summary Component" --> FE_Results

    %% Blockchain Flow
    FE_Results -- "Store Proof" --> BE_Blockchain["Backend: /blockchain/store-proof"]
    BE_Blockchain -- "Hash & Sign" --> Blockchain_Net["Blockchain Ledger (Mock)"]
    Blockchain_Net -- "TX Receipt" --> BE_Blockchain
    BE_Blockchain -- "Confirmation" --> FE_Results

    %% Data Persistence
    BE_Analyze -- "Log Metadata" --> FS_DB
    BE_Blockchain -- "Store TX Info" --> FS_DB
    
    subgraph "External Providers"
        FB_Auth
        FB_Admin
        Gemini_AI
        Blockchain_Net
        FS_DB
    end

    subgraph "Backend (FastAPI)"
        BE_Auth
        BE_Analyze
        BE_Evaluate
        BE_Summary
        BE_Blockchain
        Rule_Engine
    end

    subgraph "Frontend (React)"
        FE_Login
        Dashboard
        FE_Analyze
        FE_Results
    end
```

## Key Components

### 1. Frontend (React + Vite)
- **Pages**: `Login`, `Dashboard`, `UploadContract`, `AnalysisResult`, `BlockchainProof`, `History`.
- **Services**:
  - `api.js`: Centralized API client using `fetch` with Bearer token authentication.
  - `firebase.js`: Initializes Firebase Auth and Firestore for client-side operations.

### 2. Backend (FastAPI)
- **Auth Module**: Verifies JWT tokens from Firebase and manages user profiles in Firestore.
- **Analysis Module**:
  - **Rule Engine**: A multi-layered analysis system (Liability, Fairness, Termination, etc.).
  - **AI Integration**: Connects to Gemini/Groq for qualitative summaries and conversational AI.
- **Blockchain Module**: Generates cryptographic hashes of documents and "anchors" them to a ledger (currently mocked for demonstration).

### 3. Data & Persistence
- **Firebase Auth**: Industry-standard user management.
- **Firestore**: NoSQL database used for storing user profiles, contract metadata, and chat history.
- **Local Storage/Session**: Used by the frontend for temporary application state.
