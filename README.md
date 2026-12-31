# 🚀 AI Agents & Intelligent Workflow Automation Using n8n

### Building AI-Powered Research Assistants, Agentic RAG Systems, MCP Integrations and Automated Workflows

## 📌 Project Overview

This project demonstrates the practical implementation of Artificial Intelligence (AI), AI Agents, Retrieval-Augmented Generation (RAG), Agentic RAG, Model Context Protocol (MCP), and workflow automation using **n8n**.

The project consists of five different workflows designed to explore how AI models can interact with external tools, retrieve information, understand documents, maintain conversational context, and automate repetitive tasks.

By integrating Google Gemini, vector storage, GitHub MCP, and Gmail, this project explores how intelligent automation can simplify research activities, improve information retrieval, and connect AI systems with external services.

## 🎯 Project Objectives

- Understand the working principles of AI Agents and Agentic AI.
- Implement AI-powered research assistance.
- Explore Retrieval-Augmented Generation (RAG).
- Build document-based question-answering workflows.
- Understand and implement MCP integration.
- Connect AI agents with external tools and services.
- Implement conversational memory.
- Automate email communication using n8n.
- Explore practical applications of Generative AI and workflow automation.

## 🛠️ Technologies & Tools Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation platform |
| Google Gemini | AI language model |
| AI Agents | Intelligent task execution |
| Agentic RAG | Retrieval-oriented AI workflow |
| RAG | Document-based information retrieval |
| MCP | Connecting AI agents with external tools |
| GitHub MCP | Repository and code-related operations |
| Vector Store | Information storage and retrieval |
| Gemini Embeddings | Document embedding generation |
| Gmail API | Automated email communication |
| HTTP Request | External API integration |
| Simple Memory | Conversational context management |

## 📂 Project Workflows

### 1. Student Research Assistant Agent

**Objective:** Build an AI-powered research assistant that helps students understand research topics and retrieve relevant information.

**Workflow Components:**
- Student Research Assistant Chat
- AI Agent
- Google Gemini Chat Model
- Simple Memory
- HTTP Request Tool
- Wikipedia REST API

**How It Works:**

1. The student enters a research question through the chat interface.
2. The AI Agent understands the question.
3. Google Gemini processes the request.
4. The agent can use the HTTP Request tool to retrieve topic information from Wikipedia.
5. Simple Memory maintains conversational context.
6. The agent analyses the retrieved information.
7. It generates a structured response with explanations and examples.

**Key Features:**
- AI-powered research assistance.
- External information retrieval.
- Conversational memory.
- Structured explanations.
- Instructions to avoid inventing unsupported facts.

---

### 2. n8n MCP Integration

**Objective:** Explore Model Context Protocol (MCP) and connect an AI Agent with GitHub tools.

**Workflow Components:**
- MCP Chat
- AI Agent
- Google Gemini Chat Model
- Simple Memory
- MCP Client
- GitHub Copilot MCP Endpoint

**GitHub MCP Endpoint:**

`https://api.githubcopilot.com/mcp/`

**Integrated MCP Tools:**
- `get_me`
- `search_repositories`
- `get_file_contents`
- `list_branches`
- `list_commits`
- `list_issues`
- `list_pull_requests`
- `search_code`

**How It Works:**

1. The user enters a request through the MCP Chat interface.
2. The AI Agent processes the request using Google Gemini.
3. The MCP Client provides access to selected GitHub tools.
4. The agent can use the available tools to interact with GitHub information.
5. Simple Memory maintains conversational context.
6. The agent generates a response based on the available tool results.

**Key Features:**
- MCP-based tool integration.
- GitHub repository exploration.
- Code search capabilities.
- Repository information retrieval.
- AI-powered tool interaction.

---

### 3. GitHub Project Links – Email Automation

**Objective:** Automate the process of sharing GitHub projects, portfolio links, and project information through Gmail.

**Workflow Components:**
- Manual Trigger
- Edit Fields
- Gmail Send Message Nodes (3)

**Project Links:**

- GitHub Profile: https://github.com/kiruthikathangaraj2507
- GitHub Pages Blog: https://github.com/kiruthikathangaraj2507/n8n-workflow
- Portfolio: https://github.com/kiruthikathangaraj2507/Portfolio1

**How It Works:**

1. The workflow starts when the user clicks Execute Workflow.
2. The Edit Fields node stores the GitHub profile, blog, portfolio, and email subject.
3. The first Gmail node sends an email.
4. The second Gmail node sends another email.
5. The third Gmail node sends the final email.
6. Each email contains the project links and introductory information.

**Key Features:**
- Manual workflow execution.
- Gmail integration.
- Automated email delivery.
- Sharing multiple project links.
- Sequential email automation.

---

### 4. Agentic RAG – PDF Document Processing

**Objective:** Build a document-processing workflow that extracts information from uploaded PDF files and stores it in a vector database.

**Workflow Components:**
- On Form Submission
- Extract from File
- Simple Vector Store
- Google Gemini Embeddings
- Default Data Loader

**How It Works:**

1. The user uploads a PDF through the n8n form.
2. The Extract from File node extracts the PDF content.
3. The Default Data Loader prepares document data.
4. Google Gemini Embeddings generates vector representations.
5. The Simple Vector Store stores the processed document information.
6. The stored information can be used as the retrieval source in an AI-powered question-answering workflow.

**Key Features:**
- PDF document upload.
- Automatic text extraction.
- Gemini embedding integration.
- Vector-based information storage.
- Foundation for document-based retrieval.

**Note:** This workflow implements the document ingestion and vector storage stage. A separate retrieval and answer-generation stage is required to complete the end-to-end RAG pipeline.

---

### 5. AI Agent – College Handbook Assistant

**Objective:** Develop an AI-powered college handbook assistant that answers student questions using information retrieved from indexed college handbook documents.

**Workflow Components:**
- RAG Retrieve Chat Trigger
- AI Agent
- Google Gemini Chat Model
- Simple Memory
- Simple Vector Store
- Google Gemini Embeddings

**How It Works:**

1. The student submits a question through the chat interface.
2. The AI Agent receives the question.
3. The agent uses the connected vector store as a retrieval tool.
4. Relevant information is retrieved from indexed college handbook documents.
5. Google Gemini processes the retrieved information.
6. The AI generates a clear and concise answer.
7. Simple Memory supports conversational context.

**Key Features:**
- College handbook-based question answering.
- Document retrieval using vector storage.
- AI-powered response generation.
- Conversational memory.
- Reduced risk of unsupported answers.
- Student-friendly explanations.

**Important:** The workflow requires the relevant college handbook documents to be indexed in the vector store before document-based answers can be provided.

## 🧠 Key AI Concepts Explored

### Artificial Intelligence (AI)
Understanding how AI systems process information and perform intelligent tasks.

### AI Agents
AI systems that can understand user instructions and use connected tools to perform tasks.

### Retrieval-Augmented Generation (RAG)
A technique that retrieves relevant information from external documents and provides it as context to an AI model before generating an answer.

### Agentic RAG
An approach that combines retrieval with agent-based decision-making and tool usage.

### Model Context Protocol (MCP)
A protocol that enables AI applications to connect with external tools and data sources through a standardized interface.

### Vector Embeddings
Numerical representations of information that support similarity-based retrieval.

### Workflow Automation
Connecting different applications and services to automate multi-step processes.

## 🏗️ Overall Project Architecture

```text
                 AI & AUTOMATION PROJECT
                          |
                          |
                    n8n Platform
                          |
       ---------------------------------------
       |          |          |              |
    AI Agent     RAG        MCP        Automation
       |          |          |              |
   Gemini     PDF Upload  GitHub MCP      Gmail
       |          |          |              |
   Memory     Extract     GitHub Tools   Email
       |          |          |
   Wikipedia  Embeddings  Repository
       |          |          |
   Research   Vector      Information
   Assistant  Store       Retrieval
                  |
             College Handbook
                  |
             AI Question
             Answering
```

## ⚙️ Setup and Installation

### Prerequisites

- n8n account or self-hosted n8n instance.
- Google Gemini API credentials.
- GitHub MCP authentication.
- Gmail OAuth2 credentials.
- PDF documents for the document-processing workflow.

### Installation Steps

**Step 1: Set Up n8n**

Open your n8n instance and create a new workflow.

**Step 2: Import Workflow JSON Files**

1. Open the n8n editor.
2. Select the workflow import option.
3. Import the required JSON file.
4. Review the workflow nodes and connections.

**Step 3: Configure Credentials**

Set up the required credentials:

- Google Gemini API.
- GitHub MCP Bearer Authentication.
- Gmail OAuth2.

**Step 4: Configure the Workflows**

Verify the node connections, API configurations, and required input settings.

**Step 5: Execute and Test**

Run each workflow and verify its output.

## 📁 Project Structure

```text
AI-Agents-n8n-Automation/
│
├── README.md
│
├── workflows/
│   ├── AI Agent.json
│   ├── Agentic RAG.json
│   ├── Student Research Assistant Agent.json
│   ├── n8n MCP Demo.json
│   └── GitHub Project Links - Email Automation.json
│
└── screenshots/
    ├── ai-agent.png
    ├── agentic-rag.png
    ├── research-assistant.png
    ├── mcp-integration.png
    └── email-automation.png
```

## 💡 Applications

- Student research assistance.
- AI-powered college information systems.
- Document-based question answering.
- Automated academic information retrieval.
- GitHub repository interaction.
- Intelligent workflow automation.
- Automated project communication.

## 🚀 Future Enhancements

- Integrate additional external APIs.
- Improve document retrieval accuracy.
- Implement advanced conversational memory.
- Add more MCP-compatible tools.
- Introduce source references in AI-generated answers.
- Explore persistent vector database integration.
- Develop a unified interface for multiple AI agents.
- Implement improved error handling and workflow monitoring.

## 📚 Learning Outcomes

Through this project, I explored:

- Practical implementation of AI Agents.
- Working with Google Gemini models.
- Building RAG-based workflows.
- Understanding Agentic RAG architecture.
- Connecting external tools through MCP.
- Integrating GitHub with AI workflows.
- Processing PDF documents using n8n.
- Implementing automated Gmail communication.
- Designing interconnected intelligent workflows.

## 👩‍💻 Developer

**Kiruthika T**

AI & Data Science Student

GitHub: [@kiruthikathangaraj2507](https://github.com/kiruthikathangaraj2507)

Portfolio: [View My Portfolio](https://github.com/kiruthikathangaraj2507/Portfolio1)

## ⭐ Acknowledgement

This project represents my hands-on learning and experimentation with AI, Generative AI, AI Agents, MCP, RAG, and intelligent workflow automation using n8n.

Special thanks to **Santhoshkumar Sundararaj** for the guidance, practical learning sessions, and opportunity to explore emerging AI technologies.

---

**If you find this project interesting, feel free to explore the workflows and share your feedback!** 🚀

#ArtificialIntelligence #AIAgents #AgenticAI #RAG #AgenticRAG #MCP #n8n #GoogleGemini #WorkflowAutomation #GenerativeAI
