# RAG Agent - n8n Workflow Guide

## 1. Workflow Purpose

The **RAG Agent** creates a student-facing College Handbook Assistant. It accepts a chat question, sends it to an AI agent, and allows the agent to retrieve handbook information through an in-memory vector store.

The workflow file is named **SRA agent copy** in the export. The system prompt describes it as a College Handbook Assistant.

## 2. Workflow File

- JSON file: `RAG AGENT.json`
- Exported workflow name: `SRA agent copy`
- Trigger: Chat Trigger
- Main AI model: Moonshot Kimi
- Embeddings model: Google Gemini
- Status: Inactive in the exported JSON

## 3. Workflow Screenshot

The following screenshot shows the separate RAG document-ingestion workflow that prepares content for the vector store:

![RAG document-ingestion workflow screenshot](./screenshots/rag-document-ingestion.png)

## 4. How the Automation Was Created

### Step 1: Create the Chat Trigger

1. Add a **Chat Trigger** node.
2. Name it **RAG - Retrive workflow**.
3. Use the chat input as the workflow entry.
4. Connect this node to the **AI Agent**.

### Step 2: Add the AI Agent

Add an **AI Agent** node named **AI Agent**.

Configure the system message to define the assistant role:

- It is a College Handbook Assistant.
- It answers only from indexed college handbook documents.
- It must use the vector store before answering.
- It must not invent policies, dates, eligibility criteria, or academic rules.
- It must report when the handbook does not contain an answer.
- It should give clear, student-friendly answers.

### Step 3: Add Conversation Memory

Add **Simple Memory**.

The workflow connects it to the AI Agent using the `AI Memory` connection. Memory keeps recent context so follow-up questions can be understood within a conversation.

### Step 4: Configure the Kimi Chat Model

Add **Moonshot Kimi Chat Model** and connect it to the AI Agent using the `AI Language Model` connection.

The credentials are marked as AI Gateway managed in the export. Select or configure a valid Moonshot API or gateway credential after importing.

### Step 5: Create the In-Memory Vector Store Tool

Add **Simple Vector Store**.

Configure it with:

- Mode: **Retrieve as Tool**
- Tool description: `way to learn RAG`
- Memory key: `vector_store_key`

This makes the vector store available as a tool that the agent can call when it needs handbook information.

### Step 6: Configure Gemini Embeddings

Add **Embeddings Google Gemini**.

Connect it to **Simple Vector Store** using the `AI Embedding` connection.

The embedding node allows text to be represented numerically for vector retrieval. Configure it with the Google Gemini credential before running the workflow.

## 5. Node Connections

```text
RAG - Retrive workflow
    -> AI Agent

Simple Memory
    -> AI Agent (AI Memory connection)

Moonshot Kimi Chat Model
    -> AI Agent (AI Language Model connection)

Simple Vector Store
    -> AI Agent (AI Tool connection)

Embeddings Google Gemini
    -> Simple Vector Store (AI Embedding connection)
```

## 6. Preparing the Handbook Data

### Document-Ingestion Workflow

The uploaded screenshot shows a separate workflow named **agente RAG**:

```text
On form submission
    -> Extract from File
    -> Simple Vector Store

Embeddings Google Gemini
    -> Simple Vector Store (Embeddings connection)

Default Data Loader
    -> Simple Vector Store (Document connection)
```

The ingestion workflow performs these steps:

1. **On form submission** receives an uploaded handbook file.
2. **Extract from File** reads text from the submitted file.
3. **Simple Vector Store** inserts the extracted document into the vector index.
4. **Embeddings Google Gemini** converts text into numerical vectors.
5. **Default Data Loader** processes the extracted content as document data before insertion.

This workflow is not present in `RAG AGENT.json`. It is a separate automation used to populate the vector store that the chat agent retrieves from.

The exported workflow contains the retrieval setup but does not include a document-loading or indexing node.

Before testing, the handbook documents must be inserted into the in-memory vector store under the configured memory key:

```text
vector_store_key
```

The following indexing setup is not present in this JSON export:

- PDF/document loader
- Text splitter
- Document insert operation
- Embedding ingestion loop

The vector store must therefore be populated manually or by an additional ingestion workflow before chat queries can retrieve handbook content.

## 7. Import Instructions

1. Open n8n.
2. Import `RAG AGENT.json`.
3. Open **Moonshot Kimi Chat Model**.
4. Configure a valid Moonshot or AI Gateway credential.
5. Open **Embeddings Google Gemini**.
6. Configure a valid Google Gemini credential.
7. Add or load handbook documents into the **Simple Vector Store**.
8. Save the workflow.
9. Activate it only after the retrieval store has data.

## 8. Testing Steps

Ask a handbook question that exists in the indexed documents, for example:

```text
What attendance rules are described in the handbook?
```

For a question with no matching data, test:

```text
What is the 2099 examination policy?
```

The agent should say that the handbook does not contain the answer rather than inventing a policy.

## 9. Important Notes

- The exported workflow is inactive.
- The RAG store is in memory, so its lifetime and contents depend on n8n runtime behavior.
- The JSON does not prove that handbook documents have already been indexed.
- The export does not contain a document loader or document insertion node.
- `RAG - Retrive workflow` and `SRA agent copy` are existing names in the export; they can be renamed for clarity.
