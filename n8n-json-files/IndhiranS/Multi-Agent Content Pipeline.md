# From Topic to Publishable Draft: Inside the Multi-Agent Content Pipeline

A strong article rarely appears in one pass. It takes research, a first draft, thoughtful criticism, editing, and a concise way to share the result. The **Multi-Agent Content Pipeline** workflow in n8n turns those steps into a connected team of AI agents: each one has a defined role, and each handoff gives the next agent material to improve.

The workflow is exported as [`Multi-Agent Content Pipeline .json`](./Multi-Agent%20Content%20Pipeline%20.json). It is currently inactive, so importing it does not start processing chat messages until you configure it and activate it.

## The journey starts with a topic

The **When chat message received** trigger accepts the user's message. **Has Topic?** checks whether the chat input is empty:

- If a topic is present, **Set Topic** stores it as `topic` and sends it to the research stage.
- If it is missing, **Ask For Topic** returns: “Please send a topic to write about.”

This small check prevents the research agents from being asked to write about nothing.

## Research before writing

The **Researcher Agent** turns the topic into a concise set of facts, trends, and examples. Its instructions ask for bullet points, giving the Writer a compact brief instead of an unstructured conversation.

The researcher uses a Gemini Flash Lite chat model and has several tools available: Wikipedia, an HTTP Request configured for Wikipedia's page-summary API, a Context7 MCP client, and a reasoning tool. Its own memory is connected to the agent as well. These tools provide ways to look up relevant material; they do not guarantee that every fact is correct or current, so important claims still need human verification.

## A draft gets challenged and refined

With the research notes in hand, the **Writer Agent** creates an engaging first draft of about 300 words. It uses an OpenRouter chat model and can access a Context7 MCP client and a word-counter tool.

The draft then passes to the **Critic Agent**, which is instructed to identify the five most important weaknesses in accuracy, clarity, structure, and tone, along with specific fixes. The critic uses Gemini Flash Lite and has a readability checker that reports word count, sentence count, and average words per sentence.

Next, the **Editor Agent** receives both the original draft and the critique. Its job is to apply the feedback and return only the polished article. It is connected to an NVIDIA Nemotron chat model and a reasoning tool. Keeping critique and editing as distinct stages gives the Editor concrete feedback to work from instead of asking it to review its own first draft.

## The final handoff packages the result

The **Summarizer Agent** reads the edited article and produces a headline plus a three-bullet executive summary. A Gemini Flash Lite model powers this stage, with a separate memory connection and reasoning tool.

After the Evaluation node's `checkIfEvaluating` operation, **Compile Final Package** gathers the workflow's result into these fields:

- `topic` — the topic supplied at the start
- `article` — the edited article
- `summary` — the headline and three-bullet summary
- `wordCount` — the edited article's whitespace-separated word count
- `output` — a Markdown-formatted package containing the topic, article, and summary

The core handoff looks like this:

```text
Chat message
  -> Check for topic
  -> Researcher
  -> Writer
  -> Critic
  -> Editor
  -> Summarizer
  -> Evaluation check
  -> Compile final package
```

Each agent has its own connected language model, and several have their own memory and tools. These connections are separate from the main workflow path: for example, the Researcher’s Wikipedia tool connects to the Researcher as an AI tool, while the article itself moves from one agent to the next along the main path.

## Bringing the workflow to life

To try the exported workflow:

1. Import `Multi-Agent Content Pipeline .json` into your n8n instance.
2. Check that the selected Gemini, OpenRouter, and NVIDIA models are available to your account, and configure the required credentials.
3. Configure and authorize the Context7 MCP clients and any other external services your instance requires.
4. Review the HTTP Request destination and available tool access for your environment.
5. Save the workflow, then activate it when you are ready to test.
6. Submit a specific topic and inspect the article, summary, and `wordCount` fields in the execution output.
7. Send an empty message as a separate test and confirm that the topic prompt is returned.

The JSON stores model selections and node configuration, not working access to every service. Availability depends on your n8n setup and account permissions. The word count is a count of whitespace-separated terms, not a strict editorial guarantee that every article will meet an exact length. Treat the output as a reviewed draft: confirm sources and factual claims before publishing.
