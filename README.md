# BI CoPilot

BI CoPilot is a full-stack business intelligence assistant that lets users explore connected data by asking questions in natural language. It converts questions into SQL using database schema and conversation context, executes queries through SQLAlchemy, and presents results as tables, charts, and AI-generated explanations.

## Live Demo

[Open BI CoPilot](https://bi-co-pilot.vercel.app/login)

## Repository

[Himanshu-verma121/BI_CoPilot](https://github.com/Himanshu-verma121/BI_CoPilot)

## Features

- User sign-in and registration.
- Workspace-based data exploration.
- Database connection management.
- Schema-aware natural-language-to-SQL generation.
- SQL query execution and tabular results.
- AI-generated explanations based on query results.
- Automatic chart selection and Plotly visualizations.
- Conversation context and query history for follow-up questions.
- Backend route areas for authentication, database connections, querying, alerts, and exports.
- Anomaly-detection module in the backend project structure.
- Docker Compose and Nginx configuration for container and deployment setup.

## Screenshots

<img width="1882" height="895" alt="Screenshot 2026-10-25 145926" src="https://github.com/user-attachments/assets/801d512e-7c39-40a1-90ce-c4b2e6155f1c" />
<img width="1867" height="388" alt="Screenshot 2026-10-25 145757" src="https://github.com/user-attachments/assets/d265a1c2-bf1e-4b3b-bda6-f71b1ca35efd" />
<img width="1914" height="908" alt="Screenshot 2026-10-25 145728" src="https://github.com/user-attachments/assets/4a006c3f-5c98-479d-ab52-c42b0b38ef1c" />
<img width="1913" height="983" alt="Screenshot 2026-10-25 145648" src="https://github.com/user-attachments/assets/2a442ab5-0313-46db-834e-77481f5075a4" />
<img width="1917" height="123" alt="Screenshot 2026-10-25 145624" src="https://github.com/user-attachments/assets/47f0821c-2bac-44fe-afb7-11ec350d3912" />
<img width="1321" height="937" alt="Screenshot 2026-10-25 145601" src="https://github.com/user-attachments/assets/6341dd29-989a-4936-9599-d5261db8b64c" />
<img width="1581" height="954" alt="Screenshot 2026-10-25 145501" src="https://github.com/user-attachments/assets/37d93749-ca8f-49bb-8c1b-6fa8ec688f82" />
<img width="1329" height="903" alt="Screenshot 2026-10-25 145425" src="https://github.com/user-attachments/assets/937bf153-c09c-4620-be62-8ee239f58c89" />
<img width="914" height="969" alt="Screenshot 2026-10-14 151959" src="https://github.com/user-attachments/assets/e8a4e872-05fa-4dd5-88d8-cb67dea620d0" />
<img width="1886" height="935" alt="Screenshot 2026-11-24 160841" src="https://github.com/user-attachments/assets/ef5db113-af91-48bb-b5c2-9709ba307a45" />


## Architecture

```mermaid
flowchart LR
    U[React Frontend] --> API[Python API Backend]
    API --> AUTH[Authentication]
    API --> CONN[Database Connections]
    API --> QE[Schema-aware Query Engine]
    QE --> LLM[LangChain and Groq]
    QE --> SQL[SQLAlchemy]
    SQL --> DB[(Connected Database)]
    DB --> DF[pandas DataFrame]
    DF --> CH[Plotly Chart Payload]
    DF --> SUM[AI-generated Summary]
    CH --> API
    SUM --> API
    API --> U
```

The frontend contains React views and components for chat, login, registration, and chart display. The backend organizes API routes, configuration, database models, AI query logic, anomaly detection, authentication, caching, and export utilities.

## Query Workflow

1. The user signs in and connects a database.
2. The backend reads the database schema and provides it to the query engine.
3. The user asks a question in natural language.
4. LangChain and the configured Groq model generate SQL using schema information and recent question and SQL history.
5. The backend executes the query through SQLAlchemy and converts the result into a pandas DataFrame.
6. The response can include SQL, result data, row count, answer text, chart type, and chart payload.
7. The frontend displays the answer, query details, results, and visualization.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React, JavaScript |
| Backend | Python ASGI application, Uvicorn |
| LLM and orchestration | LangChain, LangChain-Groq, Groq API |
| Database access | SQLAlchemy |
| Data processing | pandas |
| Visualization | Plotly |
| Container and proxy configuration | Docker, Docker Compose, Nginx |

The reviewed query-engine code configures a Groq chat model as `openai/gpt-oss-120b`. The active provider and model are determined by the backend configuration.

## Run Locally

The repository contains separate frontend and backend components. Use the current `docker-compose.yml`, backend requirements, and frontend package scripts for the exact service commands and configuration.

### Backend

From the backend directory:

```bash
pip install -r requirements.txt
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

Configure the Groq API key and required database and authentication settings through the backend environment configuration. Do not commit secret values.

### Frontend

From the frontend directory:

```bash
npm install
```

Start the frontend using the development script defined in its `package.json`.

### Docker Compose

From the directory containing `docker-compose.yml`:

```bash
docker compose up --build
```

## Security and Limitations

- Generated SQL is LLM-assisted and should be treated as untrusted input.
- The reviewed SQL safety check uses a `SELECT` prefix and string checks for dangerous words. This is not a complete SQL security boundary. Use a read-only database account and enforce permissions at the database level.
- Database credentials must never be placed in frontend code, committed files, or logs.
- Workspace isolation, connection cleanup, query timeouts, and credential handling should be verified before production use.
- Chart selection is heuristic and may choose an unsuitable visualization.
- LLM-generated SQL and summaries can be incorrect. Validate important business decisions against the underlying data.

## Development Considerations

- Verify compatible versions of LangChain, `langchain-groq`, and `langchain-core` before building the backend container.
- Add integration tests for database connections, SQL generation, query execution, and chart responses.
- Strengthen SQL validation with parser-based checks and database-level read-only permissions.
- Add query timeouts and reliable database connection lifecycle handling.
- Verify authorization for every workspace, connection, and query route.
- Document supported database engines and the environment variables required by the current source code.
