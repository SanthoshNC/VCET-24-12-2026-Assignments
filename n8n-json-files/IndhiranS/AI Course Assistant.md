# AI Course Assistant - n8n Workflow Guide

## 1. Workflow Purpose

The **AI Course Assistant** is a chat-based assistant for students studying **Deep Learning**. It receives a student question, adds the fixed course syllabus information, sends the question to Google Gemini, and returns a structured academic response.

The workflow is designed to answer only from the supplied syllabus. It does not use web search or a separate document database.

## 2. Workflow File

- JSON file: `AI Course Assistant.json`
- Workflow name: `AI Course Assistant`
- Trigger: Chat Trigger
- AI model: Google Gemini
- Status: Inactive in the exported JSON

## 3. Workflow Screenshot

![AI Course Assistant workflow screenshot](./screenshots/ai-course-assistant.png)

## 4. How the Automation Was Created

### Step 1: Create a Chat Trigger

1. Add a **Chat Trigger** node.
2. Name it **Student Chat**.
3. Keep the response mode as **Last Node**.
4. Use this node as the workflow entry point.

The trigger receives:

- `sessionId` - used to identify the conversation
- `chatInput` - the student's question

### Step 2: Prepare the Course Input

Add a **Set** node named **Course Input**.

Create the following fields:

| Field | Value |
|---|---|
| `session_id` | `{{ $json.sessionId }}` |
| `subject_name` | `Deep Learning` |
| `student_question` | `{{ $json.chatInput }}` |
| `conversation_history` | Empty string |
| `course_material` | The Deep Learning syllabus supplied in the JSON |

The syllabus is embedded in this node and covers:

- Deep Networks Basics
- Convolutional Neural Networks
- Recurrent Neural Networks
- Model Evaluation
- Autoencoders and Generative Models

### Step 3: Prepare the Input Context

Add another **Set** node named **Prepare Input Context**.

This node:

- Copies `session_id`, `subject_name`, `student_question`, and `course_material`
- Reuses values from the **Course Input** node
- Replaces empty conversation history with `No previous conversation.`

### Step 4: Add the AI Prompt Chain

Add a **Basic LLM Chain** node.

Its prompt sends the workflow data to the model as four sections:

- Subject
- Course material
- Conversation history
- Student question

The system instructions require the model to:

- Use only the supplied course material
- Avoid invented facts, marks, policies, dates, or references
- Explain supported topics clearly
- Identify insufficient evidence
- Return an exact structured response format

The response format is:

```text
Answer Status: Supported / Partially Supported / Insufficient Evidence
Subject: <subject>
Topic: <topic>
Explanation: <answer>
Study Suggestions: <recommendations>
Source Reference: <syllabus unit, section or topic>
```

### Step 5: Connect Google Gemini

Add a **Google Gemini Chat Model** node named **Basic Chat Model**.

Configure:

- Model: `models/gemini-3.5-flash-lite`
- Temperature: `0.2`
- Credential: Google Gemini (PaLM) API account

Connect the model to the **Basic LLM Chain** using the `AI Language Model` connection.

### Step 6: Create the Final Response

Add a **Set** node named **Final Response**.

It prepares fields for logging and chat output:

- `execution_id`
- `execution_timestamp`
- `session_id`
- `subject_name`
- `student_question`
- `answer_status`
- `updated_conversation_history`
- `response`
- `output`

The answer status is extracted from the first line of the Gemini response.

The conversation history keeps up to five recent question-and-answer exchanges. It is formatted with `\n---\n` separators. The history is local workflow data in this export and is not stored in an external database.

## 5. Node Connections

```text
Student Chat
    -> Course Input
    -> Prepare Input Context
    -> Basic LLM Chain
    -> Final Response

Basic Chat Model
    -> Basic LLM Chain (AI Language Model connection)
```

## 6. Import Instructions

1. Open n8n.
2. Select **Workflows**.
3. Choose **Import from File**.
4. Select `AI Course Assistant.json`.
5. Open the **Basic Chat Model** node.
6. Select or create a valid Google Gemini API credential.
7. Review the syllabus text in **Course Input**.
8. Save and activate the workflow.

## 7. Testing Steps

Test with a supported question, such as:

```text
What is a convolution operation?
```

Then test a question not covered by the syllabus, such as:

```text
What is the exact examination date?
```

The expected second result is an insufficient-evidence response.

## 8. Important Notes

- The workflow is inactive until activated in n8n.
- The exported credential IDs may require reconfiguration.
- The syllabus is embedded in the workflow; changing it requires editing **Course Input**.
- Conversation history is not persisted across a new workflow execution unless the workflow is updated with external session storage.
- The model configuration and temperature do not replace the prompt restrictions.
