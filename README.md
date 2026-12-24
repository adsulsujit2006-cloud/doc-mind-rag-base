DocMind: AI Document Intelligence (RAG)

DocMind lets you upload documents and ask questions about them. It is a Retrieval-Augmented Generation (RAG) application built with Spring Boot, Spring AI, PostgreSQL + pgvector, OpenAI and React.

Features
Upload single or multiple documents (PDF, DOCX, TXT, Markdown, CSV), up to 25 MB per file and 50 MB per request
Automatic parsing, token-based chunking, embedding and indexing
Question answering with citations, across all your documents or one selected document
Streaming answers over Server-Sent Events (SSE)
Semantic similarity search over stored chunks
JWT authentication, with retrieval filtered to the logged-in user's documents
Conversation memory stored in PostgreSQL (last 10 messages sent as context)
Swagger UI for exploring the API
Screenshots
Home	Chat
Home	Chat
Similarity Search	Document Chunks
Search	Chunks
Tech Stack
Layer	Technology
Backend	Java 21, Spring Boot 4.1.0, Spring Security, Spring Data JPA
AI	Spring AI 2.0.0, OpenAI (gpt-4o-mini, text-embedding-3-small)
Database	PostgreSQL 16 with pgvector (HNSW index, cosine distance)
Parsing	Spring AI PDF reader, Apache Tika
Frontend	React 19, TypeScript, Vite 8, Tailwind CSS 4, Zustand
Tooling	Maven Wrapper, Docker Compose, springdoc-openapi
Architecture
Query
Ingestion
/api proxy + JWT
React frontend :3000
Spring Boot :8081
Parse: PDF reader / Tika
Chunk: 700 tokens
OpenAI embeddings
PostgreSQL + pgvector
Similarity search, top 5, filtered by user
OpenAI chat model

Ingestion: upload → parse → split into chunks → tag with user, document and page metadata → embed → store.

Query: question → retrieve the closest chunks → add them to the system prompt with chat history → generate an answer with citations.

Project Structure
text
.
├── src/main/java/com/substring/docmind/
│   ├── config/          # Security, JWT filter, CORS, ChatClient, OpenAPI
│   ├── controller/      # Auth, Chat and Document REST endpoints
│   ├── dto/             # Request and response objects
│   ├── entity/          # User, DocumentMetadata, Conversation, ChatMessage
│   ├── exception/       # Global exception handling
│   ├── repository/      # Spring Data JPA repositories
│   └── service/         # Parsing, ingestion, RAG, chat memory, JWT, users
├── src/main/resources/
│   ├── application.yaml       # Port, app name, active profile
│   └── application-dev.yml    # Database, AI, RAG and JWT settings
├── src/test/                  # Spring Boot context test
├── frontend/
│   ├── docmind-frontend/src/
│   │   ├── components/  # Chat, search, chunks, upload, sidebar
│   │   ├── pages/       # Login, Register
│   │   ├── services/    # API clients
│   │   ├── store/       # Zustand stores
│   │   └── types/       # Shared TypeScript types
│   └── screenshots/
├── docs/                # Design notes
├── docker-compose.yml   # PostgreSQL + pgvector
├── init.sql             # Enables vector and uuid-ossp extensions
└── pom.xml
Getting Started
Prerequisites
JDK 21
Node.js 20.19+ or 22.12+
Docker with Docker Compose
An OpenAI API key
1. Get the code
bash
git clone <your-repository-url>
cd <project-folder>
2. Start the database
bash
docker compose up -d

PostgreSQL is exposed on host port 5434.

3. Run the backend

macOS / Linux:

bash
export OPENAI_API_KEY=your-key
export JWT_SECRET=$(openssl rand -base64 48)
chmod +x mvnw
./mvnw spring-boot:run

Windows (PowerShell):

powershell
$env:OPENAI_API_KEY="your-key"
$env:JWT_SECRET="a-long-random-string-of-at-least-32-characters"
.\mvnw.cmd spring-boot:run

The API runs at http://localhost:8081. Swagger UI is at http://localhost:8081/swagger-ui.html.

4. Run the frontend

In a second terminal:

bash
cd frontend/docmind-frontend
npm install
npm run dev

Open http://localhost:3000, register an account and upload a document. The dev server proxies /api to the backend.

Configuration
Environment variables
Variable	Default	Description
OPENAI_API_KEY	demo-key (placeholder)	Required for embeddings and chat
OPENAI_CHAT_MODEL	gpt-4o-mini	Chat model
OPENAI_EMBEDDING_MODEL	text-embedding-3-small	Embedding model
DB_HOST	localhost	Database host
DB_PORT	5434	Database port
DB_NAME	docmind	Database name
DB_USER	postgres	Database user
DB_PASSWORD	postgres	Database password
JWT_SECRET	development value in config	Set your own outside local development

The vector store is configured for 1536 dimensions. If you change the embedding model, make sure the dimensions match.

RAG settings (application-dev.yml)
Property	Value	Description
app.rag.chunk-size	700	Target tokens per chunk
app.rag.top-k	5	Chunks retrieved per query
app.rag.similarity-threshold	0.0	Minimum similarity (0.0 disables the filter)

JWT tokens expire after 1 hour (jwt.expiration).

API Reference

Base path: /api/v1. All endpoints except /auth/** need the header Authorization: Bearer <token>.

Authentication
Method	Endpoint	Body
POST	/auth/register	{ "username", "email", "password" }
POST	/auth/login	{ "username", "password" }
Documents
Method	Endpoint	Description
POST	/documents/upload	Upload one file (multipart field file)
POST	/documents/upload-multiple	Upload several files (field files)
GET	/documents/user	List your documents
GET	/documents/{id}	Get document metadata
DELETE	/documents/{id}	Delete a document and its vectors
GET	/documents	List all documents (intended for admins, see limitations)
Chat and search
Method	Endpoint	Description
POST	/chat/query	Full answer with citations
POST	/chat/stream	Streamed answer (SSE), ends with [DONE]
POST	/chat/search/similarity	Matching chunks only

Chat request (only question is required):

json
{
  "question": "What are the key points?",
  "documentId": null,
  "conversationId": "3f1c2a9e-7b4d-4c1a-9a55-1d2e3f4a5b6c",
  "topK": 5,
  "minSimilarity": 0.0
}

Search request (only query is required; similaritySearch is the minimum similarity):

json
{ "query": "docker image layers", "documentId": null, "topK": 5, "similaritySearch": 0.0 }
Example
bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"demo","email":"demo@example.com","password":"demo12345"}'

curl -X POST http://localhost:8081/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"demo","password":"demo12345"}'

# Use the accessToken from the login response
curl -X POST http://localhost:8081/api/v1/documents/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@notes.pdf"
Testing and Build
bash
# Backend (the database must be running)
./mvnw test
./mvnw clean package
java -jar target/docmind-backend-0.0.1-SNAPSHOT.jar

# Frontend
cd frontend/docmind-frontend
npm run lint
npm run build
Known Limitations

This project is set up for local development. Address these before deploying it:

GET and DELETE /documents/{id} do not check ownership, so any logged-in user who knows an ID can read or delete that document.
GET /documents requires both the USER route rule and the ADMIN method rule. A user has only one role, so no one can currently call it.
/chat/query expects a conversationId. If it is omitted, the IDs used for saving, memory and the response do not match.
Chat requests do not verify that a supplied conversationId belongs to the caller.
The frontend keeps its chat list and messages in browser localStorage; the backend has no endpoint to read conversation history.
CORS allows all origins, and the config contains default database and JWT credentials.
Further Documentation
Chat memory database architecture
User document isolation analysis
Frontend build prompt
