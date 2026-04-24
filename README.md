<div align="center">
  <img src="https://raw.githubusercontent.com/JoeCardoso13/JoeCardoso13/main/assets/under-construction.svg" alt="Under Construction" />
</div>

---

# Ask My Resume

A feature built into [joecardoso.dev](https://joecardoso.dev) — a chat interface purpose-built for employers and recruiters in the SF Bay Area engineering market. Ask anything about my experience, projects, or skills. The agent answers, always grounded on real, verifiable work.

## The Idea

Most portfolio sites are static. You read what I decided to put there, in the order I put it, and hope it matches what you were looking for. This flips that.

You ask. The agent answers — pulling from my actual projects, blog posts, and resume — and shows its work while doing it.

## Key Features

**Think-Aloud Terminal UI**

The agent doesn't just return an answer. It prints its reasoning chain as it works:

```
[THOUGHT]: User asked about observability experience.
           Checking Vispyr project and cloud infrastructure work.
[TOOL CALL]: searching project metadata... done
[THOUGHT]: Found Grafana + Prometheus integration, AWS deployment pipeline.
           Synthesizing answer.
[ANSWER]: Joe's observability work centers on...
```

This is agentic orchestration made visible — not a chatbot, a reasoning agent.

**MCP-Native**

The portfolio data lives in a public MCP server hosted at `joecardoso.dev/mcp`. Connect your own Claude Desktop or local agent and audit my skills directly — no UI required.

**Grounded answers only**

Every claim the agent makes links back to a real project, commit, or published piece of writing. No hallucinated credentials.

## Stack

- MCP server hosting professional data (projects, skills, resume)
- LLM with tool-calling for retrieval + synthesis
- Terminal-aesthetic chat UI on [joecardoso.dev](https://joecardoso.dev)
