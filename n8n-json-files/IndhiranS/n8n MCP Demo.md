# n8n MCP Demo - n8n Workflow Guide

## 1. Workflow Purpose

The **n8n MCP Demo** workflow creates a Student Research Assistant that can use external tools exposed by an MCP server. The assistant receives a chat message, uses conversation memory, and may call the configured MCP client when additional tool-based information is required.

## 2. Workflow File

- JSON file: `n8n MCP Demo .json`
- Workflow name: `n8n MCP Demo`
- Trigger: Chat Trigger
- Main AI model: OpenAI
- External tool: GitHub Copilot MCP endpoint
- Status: Inactive in the exported JSON

## 3. Workflow Screenshot

![n8n MCP Demo workflow screenshot](./screenshots/n8n-mcp-demo.png)

## 4. How the Automation Was Created

### Step 1: Create the Chat Trigger

1. Add a **Chat Trigger** named **MCP Chat**.
2. Use it as the workflow entry point.
3. Connect it to the **AI Agent** node.

### Step 2: Add the AI Agent

Add an **AI Agent** node named **AI Agent**.

The system prompt assigns the agent a Student Research Assistant role:

1. Understand the research question.
2. Use available tools to retrieve information when appropriate.
3. Analyze the retrieved information.
4. Explain concepts clearly.
5. Provide structured answers with headings and examples.
6. Avoid inventing facts.
7. State when information is incomplete.

### Step 3: Add Conversation Memory

Add **Simple Memory** and connect it to the AI Agent using the `AI Memory` connection.

Memory allows the assistant to understand follow-up questions and maintain context across the conversation.

### Step 4: Configure the OpenAI Chat Model

Add **OpenAI Chat Model** and connect it to the AI Agent using the `AI Language Model` connection.

The exported model value is:

```text
gpt-6.1-terra
```

This is a model name stored in the export. Replace it with an OpenAI model available under the account or AI Gateway used in your n8n instance.

The credential is stored as an AI Gateway managed credential in the export.

### Step 5: Add the MCP Client Tool

Add **MCP Client**.

Configure it with:

- Endpoint URL: `https://api.githubcopilot.com/mcp/`
- Authentication: Bearer Auth
- Credential type: HTTP Bearer Auth

Connect the MCP client to the AI Agent using the `AI Tool` connection.

The MCP client makes the tools and capabilities exposed by the MCP endpoint available to the agent.

## 5. Node Connections

```text
MCP Chat
    -> AI Agent

Simple Memory
    -> AI Agent (AI Memory connection)

OpenAI Chat Model
    -> AI Agent (AI Language Model connection)

MCP Client
    -> AI Agent (AI Tool connection)
```

## 6. Import and Credential Setup

1. Open n8n.
2. Import `n8n MCP Demo .json`.
3. Open **OpenAI Chat Model**.
4. Select or configure a valid OpenAI or AI Gateway credential.
5. Replace `gpt-6.1-terra` if it is not available in the configured environment.
6. Open **MCP Client**.
7. Create an **HTTP Bearer Auth** credential.
8. Enter a valid bearer token for the MCP endpoint.
9. Confirm that the MCP endpoint is reachable.
10. Save and activate the workflow.

## 7. Testing Steps

Start with a simple question:

```text
Explain the purpose of a literature review in research.
```

Then test the MCP tool, for example:

```text
Use the available MCP tools to inspect a repository and summarize its README.
```

The exact tool names and available capabilities depend on the MCP endpoint and account permissions.

## 8. MCP Endpoint Notes

The workflow is configured for:

```text
https://api.githubcopilot.com/mcp/
```

Before use:

- Confirm that the endpoint is still valid.
- Confirm that your token has access.
- Verify which MCP tools are exposed.
- Test tools one at a time.
- Keep bearer tokens out of workflow JSON and source control.

## 9. Important Notes

- The exported workflow is inactive.
- The bearer credential reference is not a reusable secret.
- The model name may need to be changed for the target provider.
- MCP tool availability depends on authorization and server configuration.
- The agent should clearly report incomplete or unavailable information.
