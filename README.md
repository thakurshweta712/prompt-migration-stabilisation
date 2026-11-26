# prompt-migration-stabilisation
Making GenAI prompt migrations more predictable, measurable, and reliable.

A project exploring how developers can maintain consistent AI agent behaviour when upgrading, replacing, or migrating the underlying Large Language Model (LLM).
Changing the model is easy. Making sure your prompts still behave as expected is the hard part.

The Problem
GenAI applications often rely on carefully designed system prompts to define an agent's behaviour, instructions, constraints, response formats, and decision-making rules.

When the underlying LLM changes, even if the prompt remains exactly the same, the model may interpret instructions differently and produce unexpected outputs.

This can result in:
- Changes in instruction-following behaviour.
- Inconsistent response formats.
- Differences in reasoning and decision-making.
- Previously working edge cases failing.
- Increased prompt debugging and iteration.
- Additional regression testing before a release can be approved.
The model configuration change itself may be relatively straightforward. The more time-consuming activity is restoring and validating the expected behaviour of the application.
Why This Matters
Initial discussions with AI developers highlighted that prompt stabilisation can take approximately two working days, followed by additional end-to-end QA effort.

An early estimate of the effort involved is:
Activity	Estimated effort
Model configuration change	~30 minutes
Prompt stabilisation by AI engineering	~2 working days
End-to-end QA	~1 working day
Total	~3 person-days, plus configuration time


These are preliminary estimates from two developer interviews, not a statistically validated industry benchmark. Further interviews and observed migrations are planned to establish a more reliable baseline.
Project Vision
Build a developer-focused tool that helps teams understand and manage behavioural changes in prompts when moving between LLM models.

The broader vision is to make prompt migration a more structured process rather than relying entirely on manual inspection, repeated prompt modifications, and extensive trial and error.

The initial focus is on Gemini model migrations, with a longer-term direction towards supporting multiple LLM providers.
Proposed Product Direction
The initial product exploration focuses on:
1. Prompt Evaluation – Evaluate an existing prompt against source and target models.
2. Behaviour Comparison – Identify differences between model responses using a consistent set of test cases.
3. Issue Identification – Highlight changes in instruction-following, response structure, constraints, and edge-case handling.
4. Prompt Diagnostics – Help developers investigate which instructions may be contributing to unexpected behaviour.
5. Prompt Iteration – Explore suggested prompt modifications and allow developers to rerun evaluations.
6. Validation – Compare results against expected behaviour and track improvements across iterations.
These are proposed capabilities, not implemented features. The product scope will be refined through user research and technical validation.
Initial User Research
The problem definition is informed by two initial discussions with developers working on AI applications.
Research observation	Interview 1	Interview 2
Approximate prompt size	300 lines	700–1,000 lines
Prompt stabilisation effort	More than 2 days	About 2 days
Key challenge	Identifying behavioural differences and fixing prompts	Stabilising a large prompt after a model change


Both discussions independently highlighted the time and effort required to restore expected prompt behaviour after changing models.

Research status: Early qualitative validation. Additional interviews and observed migration exercises are required before drawing broader conclusions.
Who Is This For?
- AI engineers building and maintaining GenAI applications.
- Backend developers integrating LLMs into production systems.
- Developers responsible for AI agents and prompt configurations.
- QA engineers validating AI-powered applications.
- Technical teams managing model upgrades and migrations.
Key Success Metrics
The project will evaluate its impact through measurable engineering and quality outcomes.

Engineering efficiency
- Time required for prompt stabilisation.
- AI engineering effort per migration.
- QA effort per migration.
- Number of prompt modification and retesting iterations.
Behavioural quality
- Test-case pass rate before and after stabilisation.
- Behavioural regression rate.
- Critical failure rate.
- First-iteration success rate.
Product adoption
- Number of completed evaluations.
- Prompt suggestion acceptance rate.
- Repeat usage across migrations.
- Engineering effort saved per migration.
Success targets will be established after measuring the manual baseline and running initial pilots.
Development Roadmap
- [x] Identify the problem and define the initial scope.
- [x] Conduct two initial developer discussions.
- [x] Document preliminary engineering-effort estimates.
- [x] Create a model lifecycle research tracker.
- [x] Create a prompt stabilisation effort tracker.
- [ ] Conduct additional developer interviews.
- [ ] Validate the manual migration workflow.
- [ ] Complete competitor and technical research.
- [ ] Finalise the MVP requirements.
- [ ] Define the system architecture.
- [ ] Build the initial prototype.
- [ ] Implement prompt evaluation and response comparison.
- [ ] Test with real migration scenarios.
- [ ] Validate results with developers.
- [ ] Iterate towards an MVP release.
Current Status
Stage: Product Discovery & Research

This is an independently developed early-stage project. The repository is intended to document the problem, research findings, product decisions, technical exploration, and eventual implementation.

The application is not yet production-ready, and no public user or adoption metrics are currently available.
Long-Term Direction
The long-term ambition is to support teams building GenAI agents across different LLM providers and model versions.

As model ecosystems evolve, developers should have a reliable way to understand how their prompts behave, identify what changes, and validate that their applications continue to meet expected requirements.
Contributing
This project is currently in its discovery and early development phase.

Ideas, technical discussions, feedback, and contributions related to prompt evaluation, LLM behaviour comparison, and AI application reliability are welcome.

Please open an issue to share suggestions or discuss potential improvements.
Disclaimer
This project is an independent exploration and is not affiliated with or endorsed by Google or any LLM provider.
