This week's brief collects two sources. DevTool Weekly, issue 142, reports that agent instructions are moving out of chat prompts and into files inside the repository. The post describes three patterns. A single context file at the root. Numbered folders, one file per task. A shared folder for rules every step reads. OpenSource Fridays covers the same shift from the tooling side. Its author notes that two of the three major coding agents now read a context file automatically when a session starts.

The two sources agree on the direction of travel. Instructions live next to the code, not in a chat window. They disagree on what to do when instructions conflict. DevTool Weekly suggests keeping one file and editing it as things change. OpenSource Fridays suggests separating step rules from global rules, so a change to one does not ripple into the other. Neither source shows what a conflicted set of instructions looks like in practice, so the disagreement stays open here.

The shift matters because a file can be reviewed and a prompt cannot. Both sources describe the same failure. Teams write instructions once, then let them go stale. After weeks of use the agent follows rules nobody meant anymore. The fix in both cases is the same. Fewer rules, written where the step that needs them can read them.

One number worth watching. Adoption grew about 40 percent quarter over quarter across the tools surveyed.

Open questions remain. Neither source says how a team should check that its context files are still accurate after a refactor. Neither addresses teams larger than ten people. OpenSource Fridays adds one more gap. Neither agent reports which files it actually read during a session, so a team cannot confirm its rules were ever seen. The brief stops where the evidence stops.
The evidence is thin, and the brief says so.
