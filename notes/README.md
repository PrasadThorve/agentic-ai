# Agentic AI — Notes

## What is an AI Agent?

There are three common definitions of an AI agent:

1. **Sam Altman (OpenAI)**: an AI system that can do work for you independently.
2. **Hugging Face**: an AI system where an LLM controls the workflow.
3. **The definition most used today**: an LLM that runs tools in a loop to achieve a goal.

## Risks of Agent Frameworks

Because the LLM decides what happens next, agents give up some of the control you get from fixed code:

1. **Unpredictable path**: the agent may take different steps, call different tools, or loop differently on each run.
2. **Unpredictable output**: the final result can vary, and may be wrong or unexpected.
3. **Unpredictable costs**: the number of LLM calls and tool runs (and so tokens, time, and money) isn't known in advance.

**Solutions:**

1. **Monitor the agent**
   - **Observability**: trace each run (steps taken, tools called, tokens used) so you can see what the agent actually did.
   - **Evals**: test outputs against expected results to measure quality and catch regressions.
2. **Add guardrails**: checks and limits that keep the agent inside safe bounds.
   - **Input guardrails**: validate or filter user input before it reaches the agent (e.g. block off-topic requests or prompt injection).
   - **Output guardrails**: check the agent's response before it's used or shown (e.g. format, safety, no sensitive data).
   - **Limits**: cap the number of steps/loop iterations, tokens, time, or spend per run.
   - **Tool restrictions**: give the agent only the tools and permissions it needs.
   - **Human in the loop**: require human approval for risky or irreversible actions.

## Resources

- [Building Effective Agents (Anthropic)](https://www.anthropic.com/research/building-effective-agents)
