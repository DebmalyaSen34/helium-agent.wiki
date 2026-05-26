# Loop
This page is dedicated for designing of an agentic loop in Helium. This will allow it to perform coding tasks for longer time and verify itself.

Some of the important features that needs building are:
- [ ] Evals
- [ ] Context engineering
- [ ] Tools integration


## Evals

Making sure the agent works up to expectations. A unit test kind of philosophy.

Article: Anthropic https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents

## Context Engineering

As a session persists for longer time, the context grows larger and larger. This degrades the LLM's response so to counter this I must implement some kind of reduction. The most famous one is **Context Compaction** where the agent automatically summarizes its content to reduce the context usage.

Article: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

## Tools Integration
Current tools are basic so I need to make more complex tools for file management and searching the web.