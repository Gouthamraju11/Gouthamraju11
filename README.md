# Goutham Raju

**Software Engineer · AI/ML, Backend & Full Stack**

[Portfolio](https://gouthamraju11.github.io) · [Résumé](https://gouthamraju11.github.io/assets/Goutham_Raju_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/gouthamraju11/) · [Email](mailto:goutham.s@mailjobhub.com)

I build backend services and full-stack applications, with a focus on putting LLM systems into production. At Citigroup, I own the Python and FastAPI backend of an internal assistant that classifies operations inquiries and drafts replies grounded in policy documents. I earned my M.S. in Information Technology from Arizona State University.

## Experience

- **Citigroup · Software Engineer, AI/ML** — Built a Gemini-powered servicing workflow that reduced manual triage effort by **about 30%**. The assistant retrieves policy sections through a Pinecone-backed Model Context Protocol (MCP) tool, routes low-confidence cases to human review, and records decisions in PostgreSQL. A CI release gate checks prompt and retrieval changes against labeled historical inquiries. Classification accuracy was **about 92%** on that benchmark.
- **Neudesic, an IBM company · Software Engineer** — Built C#/.NET APIs and Angular features for three connected applications serving **2,000+ daily users**. Replaced N+1 queries with batched joins and composite indexes, cutting average response time on the affected APIs by **32%**.
- **Hexaware Technologies · Software Engineer** — Built React/Redux features and integrated Java services through Node.js and Express APIs. Optimized MongoDB aggregations over **10,000+ records per run**, reducing reporting query time by **25–35%**.

## Selected projects

| Project | What I built | Stack |
| --- | --- | --- |
| [Multi-Agent AI Document Pipeline](https://github.com/Gouthamraju11/MultiAgent-AI-DocPipeline) | Three stages classify documents, extract fields, and validate the results. The AWS implementation uses SQS retries and dead-letter queues, with DynamoDB conditional writes to handle duplicate deliveries. | Python, FastAPI, React, LangChain, Amazon Bedrock, Lambda, SQS, DynamoDB |
| **PolicyNavigator AI** | A policy search app that retrieves relevant passages, cites its sources, and flags claims that lack support in the retrieved text. | Python, OpenAI API, Chroma, Streamlit |
| [Computer-Use Automation System](https://github.com/Gouthamraju11/computer-use-automation-system) | Turns a natural-language browser task into a reusable workflow, with deterministic replay and human handoff. | TypeScript, OpenAI Responses API, Chrome |
| [Secure Task Management System](https://github.com/Gouthamraju11/Secure-Task-Management-System) | A multi-tenant task platform with JWT authentication, role-based access, and an audit log. | TypeScript, NestJS, Angular, PostgreSQL |

## Core stack

- **AI/ML:** RAG, LLM evaluation, MCP and tool calling, Gemini, OpenAI API, Amazon Bedrock, Pinecone, Chroma
- **Backend and data:** Python, FastAPI, C#, ASP.NET Core, Node.js, Express, PostgreSQL, SQL Server, MongoDB, DynamoDB
- **Frontend and cloud:** TypeScript, React, Angular, AWS, Azure, Docker, CI/CD
