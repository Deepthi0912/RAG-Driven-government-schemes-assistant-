# SchemeWise – AI-Powered Government Scheme Discovery and Eligibility Platform

An AI-powered government scheme discovery platform that helps citizens explore Indian government schemes and understand their eligibility criteria, benefits, required documents, and application procedures through natural-language conversations.

SchemeWise uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from uploaded government scheme documents and generate understandable, source-aware answers.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [How SchemeWise Works](#how-schemewise-works)
- [RAG Pipeline](#rag-pipeline)
- [Scheme-Specific Retrieval](#scheme-specific-retrieval)
- [Database Design](#database-design)
- [Application Modules](#application-modules)
- [Supported Government Schemes](#supported-government-schemes)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [API Endpoints](#api-endpoints)
- [Docker Implementation](#docker-implementation)
- [Azure Deployment](#azure-deployment)
- [Security and Reliability](#security-and-reliability)
- [Challenges and Solutions](#challenges-and-solutions)
- [Limitations](#limitations)
- [Future Enhancements](#future-enhancements)
- [Disclaimer](#disclaimer)

---

## Project Overview

SchemeWise is an AI-powered government scheme discovery and information platform designed to make government welfare information more accessible and easier to understand.

Citizens often need to navigate multiple government portals, lengthy guidelines, FAQs, and operational documents to find information about government schemes. Understanding eligibility conditions, financial assistance, application procedures, and required documentation can be difficult and time-consuming.

SchemeWise addresses this problem by combining a centralized scheme discovery interface with an AI-powered conversational assistant.

Users can ask questions in natural language instead of manually searching through lengthy PDF documents. The application retrieves relevant information from its indexed government scheme documents and uses a Large Language Model (LLM) to generate clear responses with source document references.

The platform also provides user authentication, scheme browsing, saved schemes, query history, feedback, and administrative document management.

### Project Details

| Attribute | Details |
|---|---|
| Project Name | SchemeWise |
| Project Title | AI-Powered Government Scheme Discovery and Eligibility Platform |
| Domain | E-Governance |
| Application Type | AI-powered Web Application |
| Primary Technology | Python |
| Architecture | Frontend + REST API Backend + Database + RAG |
| Deployment Platform | Microsoft Azure |
| AI Approach | Retrieval-Augmented Generation (RAG) |

---

## Problem Statement

Government schemes provide important benefits to citizens in areas such as agriculture, healthcare, housing, education, employment, and social welfare.

However, citizens may face several difficulties:

- Government scheme information is distributed across different portals and documents.
- Official guidelines can be lengthy and difficult to understand.
- Finding specific eligibility conditions requires manually searching through documents.
- Users may struggle to identify the benefits and financial assistance available under a scheme.
- Similar information appears across multiple schemes, making it difficult to identify the correct details.
- Citizens may not know which documents are required or how to apply.

**Proposed Solution:**

SchemeWise provides a centralized platform where users can discover government schemes and ask questions using natural language. Its RAG-based assistant retrieves relevant information from indexed government documents and generates context-based responses with source references.

---

## Project Objectives

1. Develop a centralized platform for discovering Indian government schemes.
2. Make government scheme information easier to access and understand.
3. Implement a Retrieval-Augmented Generation pipeline for document-based question answering.
4. Retrieve relevant information from official scheme PDFs using semantic search.
5. Generate understandable responses using a hosted Large Language Model.
6. Provide source document and page references to improve answer traceability.
7. Prevent information from unrelated schemes from being mixed during retrieval.
8. Implement user authentication and database-backed application services.
9. Provide administrative functionality to manage schemes and upload documents.
10. Deploy the application using Docker and Azure Kubernetes Service.

---

## Key Features

### 1. Government Scheme Discovery

- Browse government schemes through a centralized catalogue.
- Explore schemes organized into categories.
- View scheme descriptions, benefits, eligibility information, and related details.
- Search for schemes based on user interests.

### 2. AI-Powered Conversational Assistant

- Ask questions using natural language.
- Understand information from uploaded government scheme documents.
- Retrieve relevant passages using semantic search.
- Generate easy-to-understand answers using an LLM.
- Display available source PDF names and page references.

Example questions:

- What are the eligibility criteria for PMAY-G?
- What financial assistance is provided under PM-KISAN?
- How can a woman apply for PMMVY?
- What documents are required to apply for a particular scheme?
- Explain the application procedure for a government scheme.

### 3. User Authentication

- User registration.
- User login.
- JWT-based authentication.
- Authenticated user access to application features.

### 4. Saved Schemes

- Save schemes for future reference.
- Access previously saved schemes through the user interface.

### 5. Query History

- Maintain users' previous question-and-answer interactions.
- Allow users to revisit available conversation history.

### 6. User Feedback

- Allow users to provide feedback on AI-generated responses.
- Associate feedback with the relevant interaction.

### 7. Administrative Management

- Add and manage government scheme information.
- Organize schemes using categories.
- Upload scheme-related PDF documents.
- Track document processing status.
- Process uploaded documents and update the retrieval knowledge base.

### 8. Source-Aware Responses

- Display source document information when available.
- Preserve page-level metadata during document processing.
- Help users trace generated answers to the indexed source material.

---

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Programming Language | Python | Core application development |
| Frontend | Streamlit | User interface |
| Backend | FastAPI | REST API and application services |
| API Validation | Pydantic | Request and response validation |
| Relational Database | PostgreSQL | Structured application data |
| ORM | SQLAlchemy | Database interaction |
| Vector Database | ChromaDB | Store and retrieve document embeddings |
| Embedding Model | Sentence Transformers – `all-MiniLM-L6-v2` | Convert text into numerical vectors |
| Embedding Dimension | 384 | Vector representation size |
| LLM Provider | Groq | Hosted LLM inference |
| LLM Model | `openai/gpt-oss-120b` | Natural-language response generation |
| Authentication | JWT | Secure user authentication |
| Document Processing | PDF extraction and text-processing utilities | Extract and prepare PDF content |
| Text Splitting | Recursive Character Text Splitter | Divide documents into smaller chunks |
| Containerization | Docker | Package application and dependencies |
| Container Registry | Azure Container Registry (ACR) | Store Docker images |
| Orchestration | Azure Kubernetes Service (AKS) | Deploy and manage application containers |
| Cloud Database | Azure Database for PostgreSQL | Host relational application data |

---

## System Architecture

SchemeWise follows a layered architecture in which the frontend communicates with the FastAPI backend, while the backend coordinates database operations, document retrieval, and AI response generation.

### High-Level Architecture

```mermaid
flowchart TD
    A[User] --> B[Streamlit Frontend]
    B --> C[FastAPI Backend]

    C --> D[Authentication and Application Services]
    C --> E[PostgreSQL Database]
    C --> F[RAG Pipeline]

    F --> G[PDF Document Processing]
    G --> H[Text Extraction]
    H --> I[Text Chunking]
    I --> J[Embedding Generation]
    J --> K[ChromaDB Vector Database]

    F --> L[Semantic Retrieval]
    K --> L
    L --> M[Groq LLM]
    M --> N[Generated Answer with Sources]
    N --> B
```

### Architecture Components

**Frontend – Streamlit**

Provides the user-facing interface for scheme discovery, authentication, document-based question answering, saved schemes, and other application features.

**Backend – FastAPI**

Handles API requests, authentication, scheme and document management, database operations, and RAG processing.

**PostgreSQL**

Stores structured application data such as users, schemes, categories, document records, query history, and feedback.

**ChromaDB**

Stores document embeddings, text chunks, and associated metadata. It enables semantic retrieval of relevant information.

**Groq LLM**

Receives the user question and retrieved document context and generates a natural-language response.

---

## How SchemeWise Works

The application works through two major processes:

1. Document ingestion and indexing.
2. User query processing and answer generation.

### 1. Document Ingestion

When an administrator uploads a government scheme PDF:

1. The uploaded PDF is stored in the document collection.
2. A document record is maintained in the application database.
3. The PDF extraction service extracts text and page information.
4. Extracted content is processed and cleaned.
5. The text is divided into smaller chunks.
6. Each chunk is converted into a numerical vector using the embedding model.
7. The embeddings, chunk content, and metadata are stored in ChromaDB.

### 2. User Query Processing

When a user asks a question:

1. The question is received by the FastAPI backend.
2. The query is converted into an embedding using the same embedding model.
3. ChromaDB performs semantic similarity search.
4. Relevant chunks are retrieved from the vector database.
5. Scheme-specific metadata filtering is applied when the question concerns a particular scheme.
6. Retrieved information is passed as context to the Groq-hosted LLM.
7. The LLM generates a natural-language response based on the retrieved context.
8. The response and available source references are returned to the frontend.

---

## RAG Pipeline

RAG stands for **Retrieval-Augmented Generation**.

It combines information retrieval with language generation. Rather than relying only on the language model's pre-trained knowledge, the system retrieves relevant information from an external knowledge base and uses it as context for generating an answer.

### RAG Workflow

```mermaid
flowchart TD
    A[Government Scheme PDF Upload] --> B[PDF Text Extraction]
    B --> C[Text Cleaning]
    C --> D[Text Chunking]
    D --> E[Embedding Generation]
    E --> F[ChromaDB Storage]

    G[User Question] --> H[Query Embedding]
    H --> I[Similarity Search]
    F --> I

    I --> J[Relevant Context Retrieval]
    J --> K[Groq LLM]
    K --> L[Answer Generation]
    L --> M[Source References]
    M --> N[Response to User]
```

### RAG Processing Stages

| Stage | Description |
|---|---|
| PDF Upload | Administrator uploads government scheme documents. |
| Text Extraction | Extract text and page information from PDF files. |
| Text Cleaning | Prepare extracted text for processing. |
| Chunking | Split the text into smaller, manageable sections. |
| Embedding | Convert each text chunk into a 384-dimensional vector. |
| Indexing | Store vectors, chunk text, and metadata in ChromaDB. |
| Query Embedding | Convert the user's question into a vector. |
| Retrieval | Find relevant chunks using semantic similarity search. |
| Context Preparation | Prepare retrieved chunks as context for the LLM. |
| Generation | Groq-hosted LLM generates an answer based on the retrieved context. |
| Source References | Return available document names and page references. |

### Embedding Model

SchemeWise uses:

`sentence-transformers/all-MiniLM-L6-v2`

This model converts text into numerical vector representations containing 384 dimensions.

These vectors help the system identify semantically similar content, even when the user does not use exactly the same words as the source document.

### Vector Database

SchemeWise uses **ChromaDB** as its vector database.

The persistent collection used in the project is:

`scheme_chunks`

It stores:

- Text chunks extracted from scheme documents.
- Embeddings generated from those chunks.
- Source document metadata.
- Scheme-related metadata.
- Page information where available.

### LLM Integration

SchemeWise uses Groq for hosted LLM inference.

The configured model is:

`openai/gpt-oss-120b`

The LLM receives the user's question and the relevant retrieved context. It then generates an understandable response using the supplied information.

Groq provides the inference service; ChromaDB is responsible for document retrieval.

---

## Scheme-Specific Retrieval

One important implementation feature of SchemeWise is scheme-specific metadata filtering.

### Problem

Different government scheme documents often contain similar sections, such as:

- Eligibility criteria.
- Benefits.
- Required documents.
- Application procedures.

If all document chunks are searched together without considering their scheme association, a query about one scheme may retrieve similar-looking content from another scheme.

This can lead to mixed or irrelevant information.

### Solution

SchemeWise maintains unique Scheme IDs and Document IDs.

- Each government scheme has a unique Scheme ID.
- Each uploaded document has a unique Document ID.
- Scheme association is maintained as metadata in the document chunks.
- When a user asks about a particular scheme, the retrieval process identifies the relevant scheme and filters the search using its metadata.

After filtering, semantic similarity search is performed within the relevant scheme's document content.

### Benefits

- Improves scheme-specific retrieval accuracy.
- Reduces the possibility of mixing information between schemes.
- Maintains relationships between schemes and their source documents.
- Makes document management and retrieval more organized.

For broad questions covering multiple schemes, retrieval can consider relevant documents across schemes instead of restricting the search to a single Scheme ID.

---

## Database Design

SchemeWise uses two databases for different purposes.

### 1. PostgreSQL – Relational Database

PostgreSQL stores structured application information.

| Entity | Purpose |
|---|---|
| Users | Stores user account and authentication-related information. |
| Categories | Organizes government schemes into different categories. |
| Schemes | Stores government scheme information and metadata. |
| Documents | Maintains uploaded document records and their scheme associations. |
| Query History | Stores user questions and corresponding interaction details. |
| Feedback | Stores user feedback associated with interactions. |

SQLAlchemy is used as the Object Relational Mapper (ORM) for database operations.

### 2. ChromaDB – Vector Database

ChromaDB stores the embeddings and extracted document chunks required for semantic search.

| Configuration | Value |
|---|---|
| Database | ChromaDB |
| Storage | Persistent local vector-store directory |
| Collection | `scheme_chunks` |
| Embedding Model | `all-MiniLM-L6-v2` |
| Vector Dimension | 384 |

### Why Two Databases?

PostgreSQL and ChromaDB serve different purposes.

- PostgreSQL manages structured application records and relationships.
- ChromaDB manages vector embeddings and supports semantic retrieval.

Using both allows SchemeWise to handle application data and document-based AI retrieval efficiently.

---

## Application Modules

### User Module

- User registration and login.
- JWT-based authentication.
- Scheme discovery and browsing.
- Natural-language question answering.
- Saved schemes.
- Query history.
- Feedback submission.

### Scheme Management Module

- Add government scheme details.
- Organize schemes by category.
- Retrieve scheme information.
- Manage scheme records.

### Document Management Module

- Upload government scheme PDFs.
- Associate documents with schemes.
- Track document processing status.
- Extract and process document content.
- Generate embeddings.
- Store document chunks in ChromaDB.

### AI Assistant Module

- Accept natural-language questions.
- Generate query embeddings.
- Retrieve relevant document chunks.
- Apply scheme-specific metadata filtering.
- Generate context-based responses.
- Return available source references.

### Backend API Module

- Authentication routes.
- Scheme and category routes.
- Document management routes.
- Question-answering routes.
- Query history routes.
- Feedback routes.
- Saved scheme routes.

---

## Supported Government Schemes

The platform is designed to organize schemes across different public-service categories.

Examples of scheme documents and scheme areas handled during project development include:

| Scheme | Category | Ministry / Department |
|---|---|---|
| Pradhan Mantri Awas Yojana – Gramin (PMAY-G) | Housing and Shelter | Ministry of Rural Development |
| Pradhan Mantri Matru Vandana Yojana (PMMVY) | Women and Child Welfare | Ministry of Women and Child Development |
| Pradhan Mantri Kisan Samman Nidhi (PM-KISAN) | Agriculture | Ministry of Agriculture and Farmers Welfare |
| Pradhan Mantri Ujjwala Yojana (PMUY) | Social Welfare / Energy Access | Ministry of Petroleum and Natural Gas |
| PM Vishwakarma | Skill Development and Employment | Ministry of Micro, Small and Medium Enterprises |
| PM-YASASVI Scholarship | Education | Ministry of Social Justice and Empowerment |

The scheme catalogue and indexed document collection may vary depending on the documents configured by the administrator.

Official scheme information should always be verified through the relevant government authority.

---

## Project Structure

The following is a logical overview of the project directories. Refer to the actual repository for the exact file organization.

```text
SchemeWise/
│
├── backend/
│   └── app/
│       ├── api/
│       │   ├── auth.py
│       │   ├── schemes.py
│       │   ├── documents.py
│       │   └── ...
│       │
│       ├── services/
│       │   ├── pdf_extractor.py
│       │   ├── text_processor.py
│       │   ├── embedding_generator.py
│       │   ├── vector_store.py
│       │   ├── retriever.py
│       │   └── ...
│       │
│       ├── models/
│       ├── schemas/
│       ├── database/
│       └── main.py
│
├── frontend/
│   └── app.py
│
├── data/
│   ├── raw/
│   └── processed/
│
├── vectorstore/
│
├── k8s/
│   ├── backend-deployment.yaml
│   └── ...
│
├── Dockerfile
├── requirements.txt
├── .gitignore
├── .env.example
└── README.md
```

---

## Installation and Setup

### Prerequisites

Install the following before running the project:

- Python 3.10 or a compatible supported Python version.
- PostgreSQL.
- Git.
- A Groq API key.
- Required Python dependencies.
- ChromaDB-compatible persistent storage.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Deepthi0912/RAG-Driven-government-schemes-assistant-.git
```

Navigate to the project directory:

```bash
cd RAG-Driven-government-schemes-assistant-
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the appropriate backend configuration location.

Use `.env.example` as a reference if it is available in the repository.

Add the required database, authentication, and AI-provider configuration using the variable names expected by the application.

### Step 5: Configure PostgreSQL

Create the application database and configure its connection string.

Example:

```text
DATABASE_URL=postgresql://username:password@localhost:5432/scheme_wise
```

Replace the example values with your own local database credentials.

### Step 6: Start the Backend

Set the Python path and start FastAPI.

Windows PowerShell:

```powershell
$env:PYTHONPATH="backend"
uvicorn app.main:app --reload --app-dir backend
```

The backend will be available at:

```text
http://127.0.0.1:8000
```

FastAPI interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### Step 7: Start the Frontend

Open another terminal, activate the virtual environment, and run:

```bash
streamlit run frontend/app.py
```

The Streamlit application will normally be available at:

```text
http://localhost:8501
```

---

## Environment Configuration

SchemeWise requires environment configuration for database connectivity, authentication, and AI integration.

Typical configuration values include:

| Configuration | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL database connection |
| `GROQ_API_KEY` | Groq API authentication |
| JWT secret configuration | Sign and validate authentication tokens |

**Important:** Use the exact variable names expected by the application's configuration files. Do not commit the actual `.env` file or any API keys, passwords, database credentials, or private secrets to GitHub.

---

## API Endpoints

The FastAPI backend exposes REST API endpoints for application functionality.

| Module | Endpoint | Method | Purpose |
|---|---|---|---|
| Health | `/health` | GET | Check application health |
| Authentication | `/auth/register` | POST | Register a new user |
| Authentication | `/auth/login` | POST | Authenticate a user |
| Authentication | `/auth/me` | GET | Retrieve authenticated user information |
| Question Answering | `/api/ask` | POST | Submit a question to the AI assistant |
| History | `/api/history` | GET | Retrieve query history |
| Feedback | `/api/feedback` | POST | Submit feedback |
| Saved Schemes | `/api/saved-schemes/` | GET / POST | Access or manage saved schemes |
| Categories | `/categories` | GET | Retrieve scheme categories |
| Schemes | `/schemes` | GET / POST | Retrieve or create schemes |
| Documents | `/documents` | GET | Retrieve document records |
| Documents | `/documents/upload/{scheme_id}` | POST | Upload a scheme document |

The exact request formats, authentication requirements, and available operations are defined in the FastAPI application.

You can explore the available API operations using Swagger UI:

`http://127.0.0.1:8000/docs`

---

## Docker Implementation

Docker is used to package the application and its dependencies into container images.

This helps maintain a consistent application environment across local development and cloud deployment.

The Docker image is built using the project's Dockerfile.

Example:

```bash
docker build -t schemewise-api:v1 .
```

Run the container with the required environment configuration:

```bash
docker run -p 8000:8000 --env-file .env schemewise-api:v1
```

The container listens on port `8000` for backend API requests.

---

## Azure Deployment

SchemeWise was deployed using Microsoft Azure container and orchestration services.

### Azure Services Used

| Azure Component | Purpose |
|---|---|
| Azure Container Registry (ACR) | Stores application Docker images |
| Azure Kubernetes Service (AKS) | Runs and manages application containers |
| Azure Database for PostgreSQL | Hosts structured application data |
| Kubernetes | Manages deployments, pods, and application configuration |

### Deployment Architecture

```mermaid
flowchart TD
    A[Source Code] --> B[Docker Build]
    B --> C[Azure Container Registry]
    C --> D[Azure Kubernetes Service]

    D --> E[Frontend Pod]
    D --> F[Backend API Pod]

    F --> G[Azure Database for PostgreSQL]
    F --> H[AI Provider API]
```

### Deployment Components

**Azure Container Registry**

The Docker images are stored in Azure Container Registry.

Registry used:

`schemewiseacrqn9.azurecr.io`

Backend image repository:

`schemewise-api`

**Azure Kubernetes Service**

The application containers are deployed to the AKS cluster.

Cluster:

`schemewise-aks`

Namespace:

`schemewise`

The Kubernetes deployment manifests define the application image, container configuration, environment variables, and related deployment settings.

**Azure Database for PostgreSQL**

The application uses an Azure-hosted PostgreSQL database for persistent relational application data.

**Kubernetes Secrets**

Application and database credentials are supplied through Kubernetes Secrets rather than being hardcoded into deployment manifests.

### Deployment Verification

The Kubernetes deployment can be inspected using:

```bash
kubectl get pods -n schemewise
```

Check the deployments:

```bash
kubectl get deployments -n schemewise
```

Check the services:

```bash
kubectl get services -n schemewise
```

Check backend logs:

```bash
kubectl logs <backend-pod-name> -n schemewise
```

Check frontend logs:

```bash
kubectl logs <frontend-pod-name> -n schemewise
```

The backend and frontend pods were successfully brought to the Running state during deployment validation.

---

## Security and Reliability

Security and reliability are important considerations in SchemeWise.

- JWT-based authentication is used for protected user access.
- Database credentials and AI API keys are maintained through environment configuration and Kubernetes Secrets.
- Sensitive configuration is excluded from source control.
- Pydantic schemas are used for request and response validation.
- PostgreSQL maintains structured application data.
- ChromaDB maintains document embeddings and associated metadata.
- Scheme and document identifiers help preserve document relationships.
- Source references help users trace answers to indexed documents.
- The application should communicate when indexed information is incomplete or unavailable.

---

## Challenges and Solutions

### 1. Mixing Information from Different Schemes

**Challenge:**

Initially, semantic retrieval could return chunks from multiple scheme documents because many documents contained similar sections, such as eligibility criteria and application procedures.

**Solution:**

Introduced unique Scheme IDs and Document IDs and maintained scheme association as metadata in ChromaDB. For scheme-specific questions, metadata filtering is applied before semantic similarity search.

**Result:**

Improved scheme-specific retrieval and reduced the mixing of unrelated scheme information.

### 2. Processing Large Government PDFs

**Challenge:**

Government scheme documents can contain many pages and large amounts of text.

**Solution:**

Implemented a document processing pipeline involving text extraction, cleaning, chunking, embedding generation, and vector storage.

**Result:**

Large documents can be divided into smaller searchable sections.

### 3. Scanned PDF Documents

**Challenge:**

Some PDFs contain scanned images instead of machine-readable text. Standard text extraction cannot reliably retrieve content from such documents.

**Solution:**

Identified the need for OCR (Optical Character Recognition) for scanned documents and used searchable PDF documents for successful text extraction and indexing.

### 4. Cloud Database Connectivity

**Challenge:**

During AKS deployment, the backend initially encountered database connection configuration issues because the required database environment variable was not available inside the container.

**Solution:**

Configured Azure Database for PostgreSQL connectivity and supplied the required connection configuration through Kubernetes Secrets.

**Result:**

The backend successfully started and connected using the cloud database configuration.

### 5. Container Dependency Issues

**Challenge:**

During container deployment, missing Python dependencies caused application startup failures.

**Solution:**

Updated the dependency configuration, rebuilt the Docker image, pushed the updated image to ACR, and redeployed it to AKS.

**Result:**

The application containers reached the Running state.

---

## Limitations

- The AI assistant depends on the government scheme documents available in its indexed knowledge base.
- Answers may be incomplete if the required information is missing from the uploaded documents.
- Scanned PDFs require OCR before they can be processed through the normal text-extraction pipeline.
- Scheme rules and benefits may change, so indexed documents need periodic updates.
- The assistant provides informational guidance and does not certify a user's eligibility.
- It does not submit government applications or make benefit decisions on behalf of government authorities.
- AI-generated answers should always be checked against the relevant official government source.

---

## Future Enhancements

The platform can be extended with the following capabilities:

1. **Automated Eligibility Matching:** Develop a structured eligibility engine to compare user-provided details against scheme criteria.
2. **Multilingual Support:** Support regional languages such as Telugu, Hindi, and other Indian languages.
3. **Advanced Scheme Comparison:** Allow users to compare eligibility, benefits, and application requirements across schemes.
4. **OCR Integration:** Automatically extract text from scanned government scheme documents.
5. **Document Update Management:** Detect updated official documents and refresh only the affected vector records.
6. **Improved AI Response Speed:** Benchmark models, optimize retrieval, and improve response latency.
7. **Enhanced Monitoring:** Add application logging, performance monitoring, and error tracking.
8. **Expanded Scheme Coverage:** Integrate additional government schemes and official documentation.
9. **Improved Eligibility Guidance:** Provide more structured recommendations based on user circumstances, with clear explanations and official-source verification.

---

## Disclaimer

SchemeWise is an informational platform developed to help users discover and understand government schemes.

The information provided by the application is based on the government scheme documents available in its knowledge base. SchemeWise is not an official government portal and is not affiliated with any government ministry or department.

The platform does not guarantee eligibility, approve benefits, or submit applications on behalf of users.

Users should verify the latest eligibility criteria, benefits, deadlines, and application requirements through the relevant official government portals or authorities before applying.

---

## Author

**Project:** SchemeWise – AI-Powered Government Scheme Discovery and Eligibility Platform

**Domain:** E-Governance

**Technologies:** Python, Streamlit, FastAPI, PostgreSQL, ChromaDB, Sentence Transformers, Groq, Docker, Azure AKS.

---

*Making government scheme information easier to discover, understand, and access through AI.*
