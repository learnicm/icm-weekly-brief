## source
Anthropic Engineering — "Effective context engineering for AI agents"

## published
2025-09-29

## claims
- Context engineering is the set of strategies for curating and maintaining the optimal set of tokens during LLM inference, and Anthropic views it as the natural progression of prompt engineering.
- As agents operate over multiple turns of inference and longer time horizons, strategies are needed for managing the entire context state: system instructions, tools, MCP, external data, message history.
- Needle-in-a-haystack style benchmarking has uncovered context rot: as the number of tokens in the context window increases, the model's ability to accurately recall information from that context decreases.
- Context must be treated as a finite resource with diminishing marginal returns; LLMs have an "attention budget" that they draw on when parsing large volumes of context.
- Anthropic describes a "just in time" approach: agents maintain lightweight identifiers (file paths, stored queries, web links) and use them to dynamically load data into context at runtime using tools.
- Folder hierarchies, naming conventions, and timestamps all provide important signals that help both humans and agents understand how and when to utilize information.

## quote
"Context, therefore, must be treated as a finite resource with diminishing marginal returns."
