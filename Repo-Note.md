Welcome to the MythosNote wiki!
## Purpose
Multi-tenant AI-assisted note-taking platform for document analysis. Allows users to process files via RAG for chat, summaries, quizzes, and mindmaps.

## Key Technologies
Python, Django, PostgreSQL, pgvector, Redis, django-rq, Tailwind CSS, Flowbite, Mermaid.js, PyMuPDF, OpenRouter, Groq.

## Top-Level Structure
*   `apps/sources`: Document ingestion, text extraction, and embedding pipeline.
*   `apps/chat`: RAG-based conversational logic and session persistence.
*   `apps/generate`: Asynchronous AI tasks (quizzes, mindmaps, tables).
*   `apps/workspaces`: Logical containers for grouping sources and chats.
*   `apps/accounts`: User authentication, email verification, and quota tracking.
*   `config/`: Project settings, middleware, and primary URL routing.
*   `templates/`: Django HTML templates and UI components.
*   `static/js/`: Modular frontend logic and third-party library integrations.
*   `docker-compose.yml`: Container orchestration for web, worker, db, and redis.

## Key Concepts
*   **Workspace**: Logical container for documents; max 15 sources per unit.
*   **Source**: Uploaded document (PDF, DOCX, TXT) awaiting vectorization.
*   **SourceChunk**: 800-token document segment stored as a vector in pgvector.
*   **RAG Pipeline**: Retrieval-Augmented Generation flow for context-aware AI.
*   **Dynamic Top-K**: Variable chunk retrieval (2-8) based on similarity scores.
*   **AI Daily Quota**: Rate limits for chat, generation, and upload actions.
*   **Generate Job**: Asynchronous task for creating structured AI outputs.
*   **Magic Bytes**: File header validation to prevent extension spoofing.
*   **Mermaid.js**: Syntax used for rendering dynamic AI-generated mindmaps.
*   **json_script**: Security pattern used to mitigate Stored XSS in AI outputs.
*   **Ready Source**: Document successfully processed and available for AI context.
*   **Workspace Mutation**: Actions modifying workspace state (create, rename, delete).
*   **Email Mode**: Configurable backend for SMTP, Brevo, or console logging.
*   **RQ Worker**: Background process for long-running ingestion and AI tasks.