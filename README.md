# VCET-24-12-2026-Assignments

# AI Automation & n8n Assignments — VCET 

**Name:** Gowtham KS  
**Roll Number:** 732924ADR033  
**Department:** Artificial Intelligence & Data Science (AI&DS)  
**Institution:** Velalar College of Engineering and Technology (VCET), Erode  
**Blog / Journal:** [AI Automation Journal](https://gowtham-ks.github.io/ai-automation-journal/)

---

## Overview

This repository contains the n8n workflow JSON files completed as part of the **AI Automation Workshop** assignments held on **December 24, 2026** at VCET. The workflows cover MCP (Model Context Protocol) server/client setups, Retrieval-Augmented Generation (RAG) using vector stores, conversational AI agents with memory, and basic automation triggers.

---

## Workflows Included

1. **MCP Server Trigger & Calculator Tool**  
   Sets up an `MCP Server Trigger` node exposed with a `Calculator` tool for external MCP clients to execute arithmetic operations.

2. **Study Material Q&A Chain (Keyword Search + Guardrails)**  
   A structured LLM pipeline using a `Chat Trigger`, manual student/study material inputs, JavaScript `Code` nodes for text processing and keyword search, a conditional `Relevant Content Found?` check, `Basic LLM Chain` powered by **Google Gemini**, automated answer validation, fallback handling, session history updates, and execution state logging.

3. **Conversational AI Agent with HTTP & Wikipedia Tools**  
   An `AI Agent` connected to a `Chat Trigger`, **Google Gemini** chat model, `Simple Memory`, and external tools (`HTTP Request` and `Wikipedia`).

4. **Vector Store Data Ingestion Pipeline (Form Submission)**  
   Ingests documents submitted via an `On form submission` trigger into a `Simple Vector Store` using **Google Embeddings** and a `Default Data Loader`.

5. **RAG-Enabled AI Agent**  
   Connects a `Chat Trigger` to an `AI Agent` backed by **Google Gemini**, `Simple Memory`, an `HTTP Request` tool, and the `Simple Vector Store` (with Google Embeddings) as a retrieval tool.

6. **Gmail Automated Message Workflow**  
   Uses a manual trigger (`When clicking 'Execute workflow'`) to execute a `Gmail — Send a message` action.

7. **AI Agent with MCP Client Integration**  
   Connects a `Chat Trigger` to an `AI Agent` using **Google Gemini**, `Simple Memory`, and an `MCP Client` node to call external MCP server tools.

---

## How to Import & Run

1. Open your **n8n** instance.
2. Create a new workflow and click the top-right menu (`...`) → **Import from File**.
3. Select the desired `.json` file from this repository.
4. Configure the required credentials (e.g., **Google Gemini / PaLM API**, **Gmail OAuth2**, or your local **MCP Server URL**).
5. Save and activate/execute the workflow.
