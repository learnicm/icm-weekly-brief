fail: one sentence in brief.md is supported by no shelf file.

| sentence | supporting file | supported (yes/no) |
| --- | --- | --- |
| DevTool Weekly, issue 142, reports that agent instructions are moving out of chat prompts and into files inside the repository. | source-01.md | yes |
| The post describes three patterns. | source-01.md | yes |
| Two of the three major coding agents now read a context file automatically when a session starts. | source-02.md | yes |
| DevTool Weekly suggests keeping one file and editing it as things change. | source-01.md | yes |
| OpenSource Fridays suggests separating step rules from global rules. | source-02.md | yes |
| Adoption grew about 40 percent quarter over quarter across the tools surveyed. | none | no |

The last sentence is true of the topic but appears in neither shelf file. That is the
failure this step exists to catch. The fix belongs in 01_collect, not here.
