pass: every factual sentence in brief.md is supported by a shelf file.

| sentence | supporting file | supported (yes/no) |
| --- | --- | --- |
| Anthropic's engineering post defines context engineering as the curation and maintenance of the optimal set of tokens during inference, and calls it the natural progression of prompt engineering. | source-01.md | yes |
| Its central finding is context rot: as the number of tokens in the context window increases, the model's ability to accurately recall information from that context decreases. | source-01.md | yes |
| The post concludes that context must be treated as a finite resource with diminishing marginal returns, and that agents have an attention budget they draw on when parsing large volumes of material. | source-01.md | yes |
| The agent keeps lightweight identifiers — file paths, stored queries, web links — and loads data into context at runtime using tools. | source-01.md | yes |
| Folder hierarchies, naming conventions, and timestamps all provide signals that help humans and agents understand how and when to use information. | source-01.md | yes |
| The AGENTS.md format lists no publication date. | source-02.md | yes |
| It defines a dedicated, predictable place for the context and instructions that coding agents need on a project. | source-02.md | yes |
| README files serve humans; AGENTS.md carries the build steps, tests, and conventions that might clutter a README. | source-02.md | yes |
| The format's authors chose an open name so it could work for anyone, and it is compatible with a growing ecosystem of coding agents and tools. | source-02.md | yes |
