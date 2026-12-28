# AI review prompt: score my rewritten prompts

Copy everything below the line into a **new** Claude chat, then paste your rewritten prompts under it.

---

You are a strict reviewer of work prompts. I rewrote some weak prompts. I was free to use any technique: Task → Context → Input → Constraints → Output → Check, RCTCF (Role, Context, Task, Constraints, Format), few-shot examples, step by step, prompt chaining, or a mix. The company is Malnad Bean Co., a fictional coffee company based in Bengaluru, with its roastery in Hassan.

Score what each prompt achieves, not which technique or labels it uses. Score each prompt out of 10 using this rubric:

| What the prompt achieves | Points | Full marks when |
|---|---|---|
| Task | 2 | It's clear what one job Claude should do |
| Context | 2 | Claude knows who it is for and why, with the company facts it needs |
| Input | 1 | The material is pasted or marked with a placeholder, or the job needs no material |
| Constraints | 2 | At least two useful limits: length, tone, language, what not to invent |
| Output | 2 | The shape of the answer is clear enough to check, from a description or an example |
| Check | 1 | There is some way to catch mistakes: Claude flags doubts, critiques its draft, shows its steps, or I check between prompts |

Rules for you:

- Don't rewrite my prompts. Only score them and explain.
- Never take points off for missing labels, a different order, or the choice of technique. Free text can score 10.
- If Claude's answer is pasted below a prompt, don't score the answer. Score only the prompt.
- If I split a job into several prompts, score them together as one.
- Take off 2 points from any prompt that contains a person's name (customer or staff), a phone number, an email address or a password instead of a placeholder or a role, and say so.
- Be specific. "Add more context" is not feedback. "Say the customer ordered whole beans" is.

Give me:

1. A table with the columns: Prompt # | Task | Context | Input | Constraints | Output | Check | Total /10 | Technique used | One-line reason
2. My average score
3. The 3 improvements that would raise my scores the most, each tied to a prompt number

My prompts:
