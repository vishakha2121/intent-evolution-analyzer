# Conversational Intent Evolution Analyzer
### An AI-Powered System for Tracking Intent, Goal Progression, and Semantic Evolution Across Long Conversations

<p align="center">

  **Understand how human intentions change over time through conversational intelligence.**

  ![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
  ![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)
  ![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black)
  ![Gemini](https://img.shields.io/badge/Google-Gemini%20AI-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
  ![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</p>

---

## 1. Project Overview

**Conversational Intent Evolution Analyzer** is an AI-powered full-stack application designed to understand, analyze, and visualize how a person's intentions, goals, priorities, and conversational meaning evolve throughout long conversations.

Traditional intent classification systems typically identify the intention behind an individual message. However, human conversations are dynamic. A person's initial intention may change as they receive information, encounter challenges, explore alternatives, or develop new goals.

This project goes beyond conventional intent classification by analyzing conversations across multiple turns and identifying the progression of user intentions over time.

The system uses Google's Gemini API for natural language understanding and intent classification, alongside semantic embeddings to measure meaning similarity between consecutive messages.

It transforms unstructured conversations into structured conversational intelligence through interactive visualizations, intent timelines, semantic drift analysis, and AI-generated evolution reports.

### The Core Idea

Instead of asking:

"What does this particular message mean?"

The system asks:

- What did the user originally want?
- What is the user trying to achieve now?
- Has the user's intention changed?
- When did the change happen?
- Was the transition sudden or gradual?
- Did the user return to an earlier goal?
- How has the overall conversation evolved?
- What is the user's final objective?

The application converts these insights into a structured and understandable report.

---

## 2. Problem Statement

Human conversations rarely follow a fixed direction.

Consider a conversation in which someone initially wants to learn a programming language but gradually moves toward career preparation.

Example:

| Conversation Turn | User Message | Detected Intent |
|---|---|---|
| Turn 1 | I want to learn Python. | LEARNING |
| Turn 2 | Actually, I want to get a software engineering job. | CAREER |
| Turn 3 | I need to build some impressive projects. | PROJECT_BUILDING |
| Turn 4 | My application is crashing. Can you help me fix it? | DEBUGGING |
| Turn 5 | Now I want to prepare my resume. | JOB_APPLICATION |

A traditional classification system would classify each message independently.

However, it would not necessarily explain the larger journey.

This project addresses that limitation by connecting individual messages into an evolving intent sequence.

**Identified challenges:**

1. Intent changes are difficult to identify across lengthy conversations.
2. Individual message classification does not capture long-term goals.
3. Semantic meaning may change even when the same words or topics are used.
4. Important transitions between conversational objectives can be overlooked.
5. Understanding the overall direction of a conversation requires contextual analysis.
6. Large conversations are difficult to analyze manually.

### Proposed Solution

An intelligent conversational analysis platform that combines:

- Large Language Model-based intent classification.
- Semantic embedding analysis.
- Intent transition detection.
- Goal progression tracking.
- Conversational timeline generation.
- Natural language reporting.
- Interactive data visualization.

---

## 3. Project Objectives

The primary objectives are:

1. Develop an AI-powered conversational intent classification system.
2. Analyze multi-turn conversations rather than isolated messages.
3. Identify the evolution of user intentions across conversations.
4. Detect significant intent transitions.
5. Measure semantic similarity between consecutive messages.
6. Identify changes in conversational direction.
7. Generate understandable summaries of intent progression.
8. Visualize conversational patterns through interactive charts.
9. Maintain historical records of analyzed conversations.
10. Provide a scalable architecture for future conversational intelligence applications.

---

## 4. Key Features

### 4.1 Conversation Input and Processing

Users can provide conversations through multiple input methods.

Supported input approaches:

- Paste an entire conversation into a text editor.
- Add messages individually through a chat-style interface.
- Upload structured JSON conversation data.
- Load predefined sample conversations.

The parser identifies:

- Message content.
- Speaker information.
- Conversation order.
- Turn index.
- Individual conversational segments.

Example:

```text
User: I want to learn machine learning.
Assistant: You can begin with Python and basic statistics.
User: Actually, I want to build an AI startup.
Assistant: Let's explore some practical AI product ideas.
User: I need help designing the architecture.
Assistant: We can start with the backend and AI pipeline.
```

The system converts the conversation into structured message records.

### 4.2 AI-Powered Intent Detection

Each relevant conversational message is analyzed using Google's Gemini API.

The system identifies the primary intent behind each message.

Example intent categories:

| Intent | Description |
|---|---|
| LEARNING | Learning a skill, technology, or concept |
| CAREER | Career development and professional goals |
| DEBUGGING | Identifying and fixing technical problems |
| PLANNING | Planning activities or future tasks |
| EMOTIONAL_SUPPORT | Seeking emotional understanding or support |
| INFORMATION_SEEKING | Requesting information or explanations |
| PROBLEM_SOLVING | Finding solutions to specific problems |
| DECISION_MAKING | Evaluating alternatives and making decisions |
| CREATIVE | Creative thinking and content generation |
| SOCIAL | General social interaction |
| PROJECT_BUILDING | Developing applications or projects |
| JOB_APPLICATION | Resume, interview, and job application activities |
| OTHER | Intents that do not fit predefined categories |

Each classification contains:

- Primary intent.
- Sub-intent.
- Confidence score.
- Contextual explanation.
- Relevant message reference.

Example structured response:

```json
{
  "intent": "CAREER",
  "sub_intent": "Career transition",
  "confidence": 0.94,
  "reasoning": "The user explicitly expresses a professional employment goal."
}
```

### 4.3 Intent Evolution Tracking

This is the central feature of the application.

The system creates an ordered sequence of detected intents.

Example:

```text
LEARNING
    |
    v
CAREER
    |
    v
PROJECT_BUILDING
    |
    v
DEBUGGING
    |
    v
JOB_APPLICATION
```

The analyzer identifies:

- Initial intent.
- Intermediate intentions.
- Dominant intent.
- Final intent.
- Number of detected transitions.
- Important changes in conversational direction.

### 4.4 Intent Shift Detection

The application identifies when a conversation moves from one intention to another.

Example:

```text
Previous Intent: LEARNING
Current Intent: CAREER

Transition: LEARNING -> CAREER

Turn: 2
Transition Type: Sudden
```

The system can classify transitions into three categories:

**Sudden Shift**

A noticeable change in intention within a single transition.

**Gradual Shift**

A transition that develops progressively across multiple conversational turns.

**Reversal**

A return to an earlier intention after temporarily moving toward another objective.

Example:

```text
LEARNING -> CAREER -> LEARNING
```

These classifications should be based on surrounding conversational context rather than intent labels alone.

### 4.5 Semantic Similarity Analysis

The system uses Google's embedding API to represent message meaning as numerical vectors.

These vectors help measure semantic similarity between consecutive messages.

Cosine similarity is calculated using:

\[
Similarity(A,B)=
\frac{A \cdot B}{\|A\|\|B\|}
\]

Where:

- A represents the embedding of the previous message.
- B represents the embedding of the current message.
- A dot B represents their dot product.
- The denominator represents the product of their vector magnitudes.

Similarity values help identify semantic continuity and possible changes in meaning.

Interpretation:

- Higher similarity: Messages may share related semantic content.
- Lower similarity: Messages may indicate a change in topic or meaning.

Important: Low similarity does not automatically mean an intent shift. Semantic similarity must be interpreted alongside conversational context and intent classifications.

### 4.6 Conversational Timeline

The application presents the evolution of intentions across conversation turns.

Example:

| Turn | Intent | Confidence | Evolution |
|---|---|---|---|
| 1 | LEARNING | 0.96 | Initial |
| 2 | CAREER | 0.94 | Intent Shift |
| 3 | PROJECT_BUILDING | 0.91 | Goal Progression |
| 4 | DEBUGGING | 0.95 | Subtask |
| 5 | JOB_APPLICATION | 0.93 | New Objective |

### 4.7 AI-Generated Evolution Story

The system generates a natural language explanation of the conversation's overall progression.

Example:

"The conversation initially focused on learning Python and developing technical knowledge. As the discussion progressed, the user's primary objective shifted toward career development. The user then expressed interest in building practical projects, encountered technical challenges, and eventually moved toward job application preparation.

Overall, the conversation demonstrates a progression from skill acquisition to practical implementation and career preparation."

The report should distinguish clearly between explicitly expressed intentions and AI-inferred interpretations.

### 4.8 Interactive Analytics Dashboard

The application provides an interactive dashboard containing:

- Total conversations analyzed.
- Total messages processed.
- Number of detected intents.
- Total intent transitions.
- Dominant intent.
- Average classification confidence.
- Semantic similarity statistics.

### 4.9 Conversation History

Previously analyzed conversations can be stored in the SQLite database.

Users can:

- View past analyses.
- Open previously generated reports.
- Review intent timelines.
- Inspect detected transitions.
- Delete conversation records.
- Compare different analysis results.

### 4.10 Report Export

The application can provide downloadable analysis reports.

Supported export formats planned:

- JSON.
- PDF.

Reports can include conversation statistics, detected intents, evolution sequences, semantic similarity, and generated narrative summaries.

---

## 5. Technology Stack

The application follows a modern full-stack architecture.

### Frontend

| Technology | Purpose |
|---|---|
| React.js | Component-based user interface |
| Vite | Development server and build tool |
| Tailwind CSS | Responsive styling |
| Recharts | Interactive data visualization |
| Framer Motion | UI animations |
| Axios | Backend API communication |
| React Router | Application routing |
| JavaScript | Frontend application logic |

### Backend

| Technology | Purpose |
|---|---|
| Python 3.11+ | Core backend language |
| FastAPI | REST API framework |
| SQLAlchemy | Database ORM |
| Pydantic | Data validation |
| Uvicorn | ASGI application server |
| Python-JOSE | JWT authentication |
| Passlib | Password hashing |

### Artificial Intelligence

| Technology | Purpose |
|---|---|
| Google Gemini API | Intent classification and report generation |
| Gemini Embedding API | Semantic embeddings |
| Cosine Similarity | Semantic similarity calculation |
| Prompt Engineering | Structured AI instructions |
| JSON Response Processing | Structured model outputs |

### Database

| Technology | Purpose |
|---|---|
| SQLite | Persistent data storage |
| SQLAlchemy | Database operations |
| JSON Serialization | Embedding and structured data storage |

### Development Tools

- Visual Studio Code.
- Git.
- GitHub.
- Postman.
- Google AI Studio.
- Browser Developer Tools.

---

## 6. System Architecture

The project follows a modular three-layer architecture.

```text
                  USER
                   |
                   v
        +----------------------+
        |    React Frontend    |
        |----------------------|
        | Conversation Input   |
        | Dashboard            |
        | Analytics            |
        | Reports              |
        +----------------------+
                   |
                   | REST API
                   v
        +----------------------+
        |    FastAPI Backend   |
        |----------------------|
        | Conversation Parser  |
        | Intent Detection     |
        | Evolution Tracking   |
        | Semantic Analysis    |
        | Report Generation    |
        +----------------------+
                   |
          +--------+---------+
          |                  |
          v                  v
 +----------------+  +------------------+
 |  Gemini API    |  | Embedding API     |
 |----------------|  |------------------|
 | Intent         |  | Text Embeddings   |
 | Classification |  | Semantic Vectors  |
 | Report Summary |  | Similarity        |
 +----------------+  +------------------+
          |                  |
          +--------+---------+
                   |
                   v
        +----------------------+
        |    SQLite Database   |
        |----------------------|
        | Users                |
        | Conversations        |
        | Messages             |
        | Intents              |
        | Intent Shifts        |
        | Analysis Reports     |
        +----------------------+
```

### Architecture Workflow

1. The user submits a conversation through the React interface.
2. The frontend sends the conversation to the FastAPI backend.
3. The parser separates the conversation into individual turns.
4. The backend validates and stores the messages.
5. The intent service sends relevant messages to Gemini.
6. Gemini identifies the intent and returns structured results.
7. The embedding service generates semantic vectors.
8. The evolution service evaluates intent transitions and semantic changes.
9. The report service generates a conversational evolution summary.
10. The backend stores the analysis results.
11. The frontend retrieves structured analytical data.
12. Recharts visualizes the intent evolution and semantic patterns.

---

## 7. AI Processing Pipeline

The core processing pipeline consists of six major stages.

### Stage 1: Conversation Parsing

Input: Raw conversation text.

Processing:

- Identify speakers.
- Separate individual messages.
- Assign turn indexes.
- Normalize text.
- Validate conversation structure.

Output: Structured conversation messages.

### Stage 2: Intent Classification

Input: Individual conversational messages and relevant context.

Processing:

- Send classification prompts to Gemini.
- Identify primary intent.
- Extract sub-intent.
- Generate confidence scores.
- Validate structured responses.

Output: Intent classification records.

### Stage 3: Semantic Embedding Generation

Input: Message text.

Processing:

- Generate embedding vectors.
- Normalize vector representations if required.
- Calculate cosine similarity between consecutive messages.

Output: Semantic similarity scores.

### Stage 4: Evolution Analysis

Input:

- Ordered intent classifications.
- Semantic similarity scores.
- Conversation turn indexes.

Processing:

- Identify intent transitions.
- Detect repeated patterns.
- Identify possible reversals.
- Analyze gradual progression.
- Determine dominant intent.
- Generate timeline data.

Output: Intent evolution sequence.

### Stage 5: Report Generation

Input: Structured conversation analysis.

Processing:

- Generate an overall conversation summary.
- Describe important intent transitions.
- Identify initial and final objectives.
- Highlight dominant themes.
- Explain the overall progression.

Output: AI-generated evolution report.

### Stage 6: Visualization

Input: Analysis results.

Processing:

- Prepare chart datasets.
- Display intent distributions.
- Render timeline.
- Display transition cards.
- Visualize semantic similarity.
- Present the generated evolution story.

Output: Interactive analytics dashboard.

---

## 8. Project Directory Structure

The repository follows a modular separation between frontend, backend, database, documentation, and testing.

```text
conversational-intent-analyzer/
│
├── README.md
├── .gitignore
├── .env.example
├── docker-compose.yml
│
├── backend/
│   ├── requirements.txt
│   ├── run.py
│   ├── alembic.ini
│   │
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── database.py
│   │   │
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   ├── conversation.py
│   │   │   ├── message.py
│   │   │   ├── intent.py
│   │   │   ├── intent_shift.py
│   │   │   └── analysis_report.py
│   │   │
│   │   ├── schemas/
│   │   │   ├── __init__.py
│   │   │   ├── user_schema.py
│   │   │   ├── conversation_schema.py
│   │   │   ├── message_schema.py
│   │   │   ├── intent_schema.py
│   │   │   ├── analysis_schema.py
│   │   │   └── report_schema.py
│   │   │
│   │   ├── routers/
│   │   │   ├── __init__.py
│   │   │   ├── auth_router.py
│   │   │   ├── conversation_router.py
│   │   │   ├── analysis_router.py
│   │   │   ├── report_router.py
│   │   │   └── health_router.py
│   │   │
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── gemini_service.py
│   │   │   ├── intent_service.py
│   │   │   ├── evolution_service.py
│   │   │   ├── embedding_service.py
│   │   │   ├── report_service.py
│   │   │   └── parser_service.py
│   │   │
│   │   ├── core/
│   │   │   ├── __init__.py
│   │   │   ├── security.py
│   │   │   ├── dependencies.py
│   │   │   └── exceptions.py
│   │   │
│   │   ├── utils/
│   │   │   ├── __init__.py
│   │   │   ├── prompts.py
│   │   │   ├── intent_taxonomy.py
│   │   │   ├── text_cleaner.py
│   │   │   └── logger.py
│   │   │
│   │   └── constants/
│   │       ├── __init__.py
│   │       └── app_constants.py
│   │
│   ├── db/
│   │   ├── init_db.py
│   │   └── migrations/
│   │
│   ├── data/
│   │   └── .gitkeep
│   │
│   ├── tests/
│   │   ├── __init__.py
│   │   ├── test_intent_service.py
│   │   ├── test_evolution_service.py
│   │   ├── test_parser_service.py
│   │   └── test_api.py
│   │
│   └── scripts/
│       ├── seed_data.py
│       └── sample_conversations/
│           ├── sample_1.txt
│           ├── sample_2.txt
│           └── sample_3.txt
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   │
│   ├── public/
│   │   ├── favicon.svg
│   │   └── logo.svg
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       │   ├── axiosClient.js
│       │   ├── authApi.js
│       │   ├── conversationApi.js
│       │   ├── analysisApi.js
│       │   └── reportApi.js
│       │
│       ├── routes/
│       │   ├── AppRoutes.jsx
│       │   └── ProtectedRoute.jsx
│       │
│       ├── context/
│       │   ├── AuthContext.jsx
│       │   └── ThemeContext.jsx
│       │
│       ├── hooks/
│       │   ├── useAuth.js
│       │   ├── useConversation.js
│       │   ├── useAnalysis.js
│       │   └── useDebounce.js
│       │
│       ├── pages/
│       │   ├── LandingPage.jsx
│       │   ├── LoginPage.jsx
│       │   ├── RegisterPage.jsx
│       │   ├── DashboardPage.jsx
│       │   ├── NewAnalysisPage.jsx
│       │   ├── AnalysisResultPage.jsx
│       │   ├── HistoryPage.jsx
│       │   ├── ReportDetailPage.jsx
│       │   └── NotFoundPage.jsx
│       │
│       ├── components/
│       │   ├── layout/
│       │   ├── ui/
│       │   ├── conversation/
│       │   ├── analysis/
│       │   ├── report/
│       │   └── charts/
│       │
│       ├── utils/
│       │   ├── intentColors.js
│       │   ├── formatters.js
│       │   ├── validators.js
│       │   └── constants.js
│       │
│       └── assets/
│           ├── images/
│           └── icons/
│
└── docs/
    ├── API_DOCS.md
    ├── ARCHITECTURE.md
    ├── SETUP_GUIDE.md
    ├── INTENT_TAXONOMY.md
    └── screenshots/
```

---

## 9. Database Design

The application uses SQLite for persistent storage.

SQLAlchemy provides ORM-based database access.

### 9.1 Users Table

Stores registered user information.

| Column | Type | Description |
|---|---|---|
| id | INTEGER | Primary key |
| email | VARCHAR | Unique email |
| username | VARCHAR | Username |
| password_hash | VARCHAR | Hashed password |
| created_at | DATETIME | Registration timestamp |

### 9.2 Conversations Table

Stores conversation-level information.

| Column | Type | Description |
|---|---|---|
| id | INTEGER | Primary key |
| user_id | INTEGER | User reference |
| title | VARCHAR | Conversation title |
| raw_text | TEXT | Original conversation |
| turn_count | INTEGER | Total messages |
| status | VARCHAR | Processing status |
| created_at | DATETIME | Creation timestamp |

### 9.3 Messages Table

Stores individual conversation turns.

| Column | Type | Description |
|---|---|---|
| id | INTEGER | Primary key |
| conversation_id | INTEGER | Conversation reference |
| turn_index | INTEGER | Message sequence |
| speaker | VARCHAR | User or assistant |
| content | TEXT | Message content |
| timestamp | DATETIME | Message timestamp |

### 9.4 Intents Table

Stores AI-generated intent classifications.

| Column | Type | Description |
|---|---|---|
| id | INTEGER | Primary key |
| message_id | INTEGER | Message reference |
| intent_label | VARCHAR | Primary intent |
| confidence | FLOAT | Confidence score |
| sub_intent | VARCHAR | Secondary intent |
| reasoning | TEXT | Classification explanation |
| embedding_vector | TEXT | Serialized embedding |
| created_at | DATETIME | Classification timestamp |

### 9.5 Intent Shifts Table

Stores detected transitions.

| Column | Type | Description |
|---|---|---|
| id | INTEGER | Primary key |
| conversation_id | INTEGER | Conversation reference |
| from_message_id | INTEGER | Previous message |
| to_message_id | INTEGER | Current message |
| from_intent | VARCHAR | Previous intent |
| to_intent | VARCHAR | New intent |
| shift_type | VARCHAR | Transition category |
| similarity_score | FLOAT | Semantic similarity |
| detected_at | DATETIME | Detection timestamp |

### 9.6 Analysis Reports Table

Stores generated analytical reports.

| Column | Type | Description |
|---|---|---|
| id | INTEGER | Primary key |
| conversation_id | INTEGER | Conversation reference |
| summary | TEXT | Overall summary |
| evolution_story | TEXT | Narrative report |
| dominant_intent | VARCHAR | Most frequent intent |
| total_shifts | INTEGER | Number of transitions |
| intent_sequence | TEXT | Serialized intent sequence |
| created_at | DATETIME | Report timestamp |

---

## 10. Backend API Documentation

The backend exposes RESTful APIs through FastAPI.

Base URL:

```text
http://localhost:8000
```

Interactive API documentation:

```text
http://localhost:8000/docs
```

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/auth/register | Register a new user |
| POST | /api/auth/login | Authenticate a user |
| GET | /api/auth/me | Retrieve current user |

### Conversation APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/conversations | Create a conversation |
| GET | /api/conversations | Retrieve conversations |
| GET | /api/conversations/{id} | Retrieve conversation details |
| DELETE | /api/conversations/{id} | Delete a conversation |

### Analysis APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/analysis/{conversation_id}/run | Start analysis |
| GET | /api/analysis/{conversation_id}/status | Check analysis status |
| GET | /api/analysis/{conversation_id}/intents | Retrieve detected intents |
| GET | /api/analysis/{conversation_id}/timeline | Retrieve intent timeline |
| GET | /api/analysis/{conversation_id}/shifts | Retrieve intent transitions |
| GET | /api/analysis/{conversation_id}/distribution | Retrieve intent distribution |

### Report APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/reports/{conversation_id} | Retrieve analysis report |
| POST | /api/reports/{conversation_id}/regenerate | Regenerate report |
| GET | /api/reports/{conversation_id}/export | Export report |

### Health APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/health | Backend health status |
| GET | /api/health/gemini | Gemini API connectivity check |

---

## 11. Frontend Application Pages

### Landing Page

Introduces the platform and its capabilities.

Components:

- Project introduction.
- Hero section.
- Feature highlights.
- Technology overview.
- Call-to-action buttons.

### Authentication Pages

Provides registration and login functionality.

Features:

- User registration.
- Secure authentication.
- JWT-based session management.
- Form validation.

### Dashboard

Provides an overview of conversational analysis activities.

Features:

- Total conversations.
- Total analyzed messages.
- Detected intent statistics.
- Recent analysis history.
- New analysis action.

### New Analysis Page

Allows users to submit conversations.

Features:

- Large conversation input area.
- Sample conversation loader.
- Manual turn creation.
- JSON input support.
- Conversation validation.
- Analyze action.

### Analysis Result Page

The main analytical interface.

Components:

- Conversation summary.
- Dominant intent.
- Intent timeline.
- Intent distribution chart.
- Intent transition cards.
- Semantic similarity chart.
- Turn-by-turn intent table.
- AI-generated evolution story.
- Report export functionality.

### History Page

Displays previously analyzed conversations.

Features:

- Conversation listing.
- Analysis date.
- Conversation title.
- Intent summary.
- Report navigation.
- Delete functionality.

### Report Detail Page

Displays the complete analysis report for a selected conversation.

---

## 12. Visualization and Analytics

The application uses Recharts for interactive data visualization.

### Intent Timeline Chart

Displays the detected intent sequence across conversation turns.

X-axis: Conversation turn.

Y-axis: Intent category or encoded intent value.

Purpose: Understand how the primary conversational objective changes over time.

### Intent Distribution Chart

Displays the frequency of each detected intent.

Chart types:

- Pie chart.
- Donut chart.
- Bar chart.

Purpose: Identify dominant conversational themes.

### Intent Evolution Flow Diagram

Displays transitions between different intent categories.

Example:

```text
LEARNING
    |
    v
CAREER
    |
    v
PROJECT_BUILDING
    |
    v
DEBUGGING
    |
    v
JOB_APPLICATION
```

Purpose: Understand the overall direction of the conversation.

### Semantic Drift Chart

Displays cosine similarity scores between consecutive messages.

X-axis: Conversation turn.

Y-axis: Semantic similarity score.

Purpose: Identify possible changes in conversational meaning.

### Intent Transition Cards

Example:

```text
Transition Detected

From: LEARNING
To: CAREER

Turn: 2

Type: Sudden

Similarity: 0.42
```

---

## 13. Installation and Setup

Follow these instructions to configure the project locally.

### Prerequisites

Install the following software:

| Software | Requirement |
|---|---|
| Python | 3.11 or later |
| Node.js | 20 or later |
| npm | Compatible with Node.js |
| Git | Latest stable version |
| VS Code | Recommended |
| Google Gemini API Key | Required for AI analysis |

No dedicated GPU is required.

The AI inference and embedding operations are handled through Google's cloud APIs.

### Step 1: Clone the Repository

```bash
git clone https://github.com/vishakha2121/intent-evolution-analyzer.git
```

Navigate into the project directory:

```bash
cd intent-evolution-analyzer
```

### Step 2: Backend Setup

Navigate to the backend:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate it on Windows CMD:

```cmd
venv\Scripts\activate
```

Activate it on PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the backend directory.

Example:

```env
GEMINI_API_KEY=your_gemini_api_key

DATABASE_URL=sqlite:///./data/app.db

JWT_SECRET_KEY=your_secure_secret_key

JWT_ALGORITHM=HS256

ACCESS_TOKEN_EXPIRE_MINUTES=30

DEBUG=True
```

Obtain your Gemini API key through:

https://aistudio.google.com/apikey

Never commit your actual API key to GitHub.

### Step 4: Initialize the Database

Run the database initialization script:

```bash
python -m db.init_db
```

The application should initialize the SQLite database and create the required tables.

### Step 5: Start the Backend

Run:

```bash
uvicorn app.main:app --reload
```

Backend URL:

```text
http://localhost:8000
```

Swagger documentation:

```text
http://localhost:8000/docs
```

### Step 6: Frontend Setup

Open another terminal.

Navigate to the frontend directory from the project root:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a frontend `.env` file:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Start the development server:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

---

## 14. Environment Configuration

The application uses environment variables to manage configuration.

| Variable | Description |
|---|---|
| GEMINI_API_KEY | Google Gemini API key |
| DATABASE_URL | SQLite database connection |
| JWT_SECRET_KEY | JWT signing secret |
| JWT_ALGORITHM | Token signing algorithm |
| ACCESS_TOKEN_EXPIRE_MINUTES | Authentication expiry |
| DEBUG | Development mode |
| VITE_API_BASE_URL | Backend API URL |

Use `.env.example` to document required configuration variables.

Never upload `.env` files containing credentials.

---

## 15. Testing

Testing ensures that the application behaves correctly across the main processing stages.

### Backend Testing

Run the test suite:

```bash
pytest
```

Individual tests can be executed using:

```bash
pytest tests/test_parser_service.py
```

```bash
pytest tests/test_intent_service.py
```

```bash
pytest tests/test_evolution_service.py
```

```bash
pytest tests/test_api.py
```

### Important Test Scenarios

**Conversation Parsing**

- Valid multi-turn conversation.
- Missing speaker labels.
- Empty messages.
- Invalid conversation format.
- Conversations containing special characters.

**Intent Classification**

- Learning-related messages.
- Career-related messages.
- Technical debugging messages.
- Ambiguous messages.
- Low-confidence classifications.

**Evolution Tracking**

- No intent change.
- Single intent transition.
- Multiple intent transitions.
- Gradual progression.
- Reversal patterns.

**Semantic Analysis**

- Highly similar messages.
- Semantically unrelated messages.
- Repeated messages.
- Empty or invalid embedding inputs.

**API Testing**

- Conversation creation.
- Analysis execution.
- Report retrieval.
- Invalid requests.
- Authentication failures.

### Frontend Testing

Verify:

- Navigation between pages.
- Conversation submission.
- API integration.
- Chart rendering.
- Loading indicators.
- Error handling.
- Responsive layouts.

---

## 16. Security Considerations

Security is an important consideration when processing conversational data.

Recommended practices:

1. Store passwords using secure password hashing.
2. Protect private endpoints using authentication.
3. Never expose API keys in frontend code.
4. Keep environment files out of version control.
5. Validate incoming conversation data.
6. Restrict users to their own conversation records.
7. Avoid logging sensitive conversational content.
8. Apply request size limits.
9. Validate uploaded JSON files.
10. Use HTTPS in production deployments.

Conversations may contain personal or confidential information. Users should be informed when content is sent to external AI services for processing.

---

## 17. Performance and Optimization

The project is designed to operate without dedicated GPU hardware.

Performance improvements can include:

### API Optimization

- Batch requests where supported.
- Reduce unnecessary model calls.
- Retry transient failures.
- Apply exponential backoff.
- Respect provider rate limits.

### Embedding Optimization

- Reuse previously generated embeddings.
- Store embeddings for future analysis.
- Avoid recalculating unchanged message vectors.
- Calculate similarity locally after retrieving vectors.

### Database Optimization

- Add indexes to frequently queried columns.
- Use pagination for conversation history.
- Avoid loading unnecessary message records.
- Use efficient SQLAlchemy queries.

### Frontend Optimization

- Lazy-load report pages.
- Use responsive chart containers.
- Avoid unnecessary component re-renders.
- Paginate long conversation histories.

---

## 18. Limitations

The application has certain limitations that should be considered.

1. Intent classification depends on the quality and context of AI-generated responses.
2. Confidence scores represent model-reported confidence and are not guaranteed statistical probabilities.
3. Semantic similarity does not directly measure intent similarity.
4. Similarity thresholds may require experimentation.
5. Ambiguous conversational messages may require surrounding context.
6. Gemini API availability and rate limits can affect processing.
7. Long conversations may require chunking and contextual summarization.
8. SQLite is suitable for practice and smaller workloads but may require migration for larger production systems.
9. Gradual intent shifts and reversals require contextual interpretation rather than simple label comparison.

---

## 19. Future Enhancements

The architecture provides opportunities for additional capabilities.

### Advanced Conversational Intelligence

- Multi-level intent classification.
- Context-aware intent detection.
- Long-term goal tracking.
- User preference evolution.
- Contradiction detection.
- Intent confidence calibration.
- Conversation summarization memory.

### Advanced AI Capabilities

- Multi-agent conversational analysis.
- LangGraph-based processing workflows.
- Multi-model comparison.
- Advanced semantic clustering.
- Explainable AI insights.
- Cross-conversation intent comparison.

### Advanced Visualization

- Interactive Sankey diagrams.
- Intent transition networks.
- Semantic similarity heatmaps.
- Conversation comparison dashboard.
- Goal progression graphs.

### Enterprise Capabilities

- PostgreSQL database support.
- Background task processing.
- Redis caching.
- Role-based access control.
- Multi-user workspaces.
- API rate limiting.
- Cloud deployment.
- Monitoring and observability.

### Additional Input Sources

- Chat export integration.
- JSON conversation imports.
- Customer support transcripts.
- AI assistant conversation histories.
- Customer feedback conversations.

---

## 20. Real-World Applications

This project can be extended into multiple practical domains.

### AI Personal Assistants

Understand how a user's goals and preferences change across multiple interactions.

### Customer Support Intelligence

Track how customer problems evolve throughout support conversations.

### Career Guidance Platforms

Identify changes in career goals, learning interests, and professional priorities.

### Educational Platforms

Understand how students move from learning concepts to solving practical problems.

### Business Intelligence

Analyze customer conversations to identify changing requirements and purchasing intentions.

### Conversational AI Evaluation

Evaluate whether AI assistants correctly understand and follow changing user objectives.

### Mental Wellness Applications

With appropriate consent, privacy safeguards, and professional oversight, analyze conversational patterns related to changing support requests. The system should not be treated as a diagnostic tool.

---

## 21. Sample Expected Output

Consider the following conversation:

```text
User: I want to learn Python.

Assistant: Python is a great programming language to start with.

User: Actually, I want to get an AI engineering job.

Assistant: You should focus on Python, machine learning, and AI projects.

User: I want to build a real-world AI project.

Assistant: Let's design an AI-powered application.

User: My application is giving an API error.

Assistant: Let's debug the API integration.

User: Now I need to prepare for AI engineering interviews.
```

Illustrative analysis:

| Metric | Result |
|---|---|
| Total Messages | 10 |
| Primary User Intent Categories | 5 |
| Initial Intent | LEARNING |
| Dominant Intent | Depends on classification frequency |
| Final Intent | CAREER / INTERVIEW_PREPARATION |
| Intent Evolution | Learning → Career → Project Building → Debugging → Interview Preparation |

Expected evolution narrative:

"The conversation begins with a learning objective focused on Python programming. It gradually transitions toward career development in AI engineering. The user then expresses an interest in building practical applications, encounters a technical challenge, and finally moves toward interview preparation. This indicates a progression from foundational learning to practical implementation and career readiness."

*Note: This is an illustrative expected result, not a measured output from a completed application run.*

---

## 22. GitHub Repository

**Repository Name:** intent-evolution-analyzer

**GitHub Username:** vishakha2121

**Repository URL:**

https://github.com/vishakha2121/intent-evolution-analyzer

**Clone Command:**

```bash
git clone https://github.com/vishakha2121/intent-evolution-analyzer.git
```

---

## 23. Contribution Guidelines

Contributions and suggestions are welcome.

To contribute:

1. Fork the repository.
2. Create a new feature branch.
3. Implement your changes.
4. Test your implementation.
5. Commit your changes.
6. Push your branch.
7. Submit a pull request.

Example:

```bash
git checkout -b feature/new-analysis

git add .

git commit -m "Add conversational analysis enhancement"

git push origin feature/new-analysis
```

---

## 24. License

This project can be distributed under the MIT License.

If you choose the MIT License, add a `LICENSE` file containing the standard MIT License text and your copyright information.

---

## 25. Author

**Vishakha Vinod Katmore**

Generative AI / Machine Learning Engineer

GitHub: [@vishakha2121](https://github.com/vishakha2121)

LinkedIn: [Vishakha Katmore](https://www.linkedin.com/in/vishakha-katmore-402780278/)

---

## 26. Final Note

Conversational Intent Evolution Analyzer explores an important direction in conversational artificial intelligence: understanding not only what people say, but also how their intentions, objectives, and meaning evolve throughout interactions.

By combining Large Language Models, semantic embeddings, intent classification, contextual analysis, and interactive visualization, this project provides a foundation for building more context-aware and goal-oriented conversational intelligence systems.

**The ultimate objective is to transform long conversations into structured, explainable, and actionable insights.**

---

<p align="center">

  **Built with Python, React, FastAPI, and Google Gemini AI.**

  *Understanding conversations beyond individual messages.*

</p>