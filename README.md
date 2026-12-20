```
# DevPilot

DevPilot is a full-stack, AI-powered codebase assistant built with **Java Spring Boot** and **Next.js**. It lets developers connect their GitHub repositories, index their source code into a vector database, and chat with their codebase using natural language with accurate file citations.

---

## Technical Architecture &amp; RAG Pipeline

DevPilot uses a Retrieval-Augmented Generation (RAG) pipeline to query codebases efficiently:

1. **OAuth Authentication:** Users log in securely using GitHub OAuth2.
2. **Repository Fetching &amp; Chunking:** Repositories are fetched via GitHub API, and code files are split into structured chunks.
3. **Vector Embeddings:** Code chunks are converted into vector embeddings via Spring AI and stored in PostgreSQL using the `pgvector` extension.
4. **Context Retrieval:** Similarity search runs against PostgreSQL to retrieve relevant code snippets for a user query.
5. **Streaming QA:** Spring Boot streams answer tokens back to the frontend using Server-Sent Events (SSE) along with source file citations.

---

## Tech Stack

### Backend
* **Language:** Java 21 / 17
* **Framework:** Spring Boot 3
* **Modules:** Spring Web, Spring Data JPA, Spring AI, Spring Security (OAuth2), Lombok
* **Database:** PostgreSQL with `pgvector`
* **Build Tool:** Maven

### Frontend
* **Framework:** Next.js (React)
* **Language:** TypeScript
* **Styling:** Tailwind CSS, Shadcn UI
* **Icons &amp; Components:** Lucide Icons, Streamdown

### Infrastructure
* **Containerization:** Docker &amp; Docker Compose

---

## Key Features

- **GitHub OAuth2 Login:** Seamless authentication and repository access.
- **Repository Management Dashboard:** View all public and private repositories with language and indexing badges.
- **Asynchronous Code Indexing:** Background worker threads parse files and generate vector embeddings.
- **Context-Aware Code Chat:** Real-time AI streaming responses to queries about functions, architecture, and logic.
- **Clickable File Citations:** Exact file path citations attached to AI answers.

---

## Local Setup Instructions

### Prerequisites
- Java 17 or 21 JDK
- Node.js (v18+) &amp; npm
- Docker Desktop
- OpenAI API Key
- GitHub OAuth Application credentials

### 1. Start Vector Database
```bash
docker compose up -d

```

### 2\. Configure Backend Credentials

Set your credentials in `backend/src/main/resources/application.properties`:

```
spring.datasource.url=jdbc:postgresql://localhost:5433/devpilot
spring.datasource.username=postgres
spring.datasource.password=postgres

spring.ai.openai.api-key=YOUR_OPENAI_API_KEY
spring.security.oauth2.client.registration.github.client-id=YOUR_GITHUB_CLIENT_ID
spring.security.oauth2.client.registration.github.client-secret=YOUR_GITHUB_CLIENT_SECRET
```