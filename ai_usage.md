# How I used AI

I wrote my first answers in Notion without AI. Before any work, I told the AI how I wanted to work: one section at a time, clarifying questions before proposals, concise answers, and me in the loop. I installed a questioning skill (grilling, from mattpocock/skills) and put those rules in a CLAUDE.md in this repo. I also pointed the AI to existing work from my day job as inspiration only; nothing was copied. The AI then reviewed each section and showed me its changes before anything was kept. I checked its output by asking for explanations until I understood them (for example the NRR cohort rule, and the SQL explained step by step on the sample customers), by catching contradictions and flawed rules in its drafts, and by approving every push myself.

## Appendix: my first two prompts

Kept as written. In the second, internal references are removed.

**Prompt 1: how I wanted the AI to work, before any task**

```text
I need to work on a project, but before we start, I want to detail clearly how I want us to work together:

1. I will paste a detailled prompt explaining what parts of the project I already work on and which parts I need some help/additional input.
2. I don't need you to create a full solution fast, rather work on each section separately and show me your proposal so I can give feedback.
3 .I would like you to ask clarifying questions from me before proposing your solutions.
3. I would like you to prioritize conciseness over verbosity in your answers.

In other words, I want to fully be in the loop and not just passively review a final solution that I don't fully understand.

Before we get started with the actual work, do you know if there are any public skills, plugins that can help you follow these guidelines in the best way?
Examples I have in my mind: matt pocock skills, ponytail.

Can we make a web search to see if we find anything relevant?
```

**Prompt 2: the project prompt**

```text
Ready, here's my project prompt:

I am working on the case study detailed in this pdf, and I already submitted my answers/thoughts to all the test questions without using AI in this notion doc.

Please take your time to read through both files.

What I need from your side:

1. For each section, please check my answers and improve them or contradict them where needed. Always show me your changes first.
2. Follow the claude.md guidelines in the repo (https://github.com/Steve389/Tessera_Case_Study/tree/main) and use the skill grilling where necessary. Also, follow the guidelines defined in the case study: "We want to see how you think about data, how you design for trust, and how you communicate."
3. After I approve each section, we push it to the repo.
4. At the end of our work, please create a summary of this claude session in order to answer the last question : "Also add a short paragraph on how you used AI for this case and how you checked its output." DO NOT include any external link other than the case study repo and the case study notion doc.

Section specific notes (where needed)

What's going on (max one page, for your manager).

In the what would you leave for later section, I mention creating a unified semantic and context layer. I think it would be good to create a separate md file in the repo that explains more in detail how this infrastructure would be set up in a later stage. I won't go into much detail in the message for my manager, but I'll just tell him he can check the md file to get more detail.

Use these sources as reference

- [internal references removed]

For the context layer specifically, if you have other ideas on how to integrate the external business context we have for analytics.mrr_monthly, let me know.

The NRR you would certify

In my notion doc, I say I would not change the underlying data model analytics.mrr_monthly.

If I'm wrong, tell me and propose an alternative solution.
Also, add more dbt tests than the ones I listed if needed.

Making the assistant trust-worthy

Feel free to provide test questions and golden queries to add to the semantic layer in a later stage. Use the ai_verified_queries section in the existing semantic views as reference ([internal references removed]).
```
