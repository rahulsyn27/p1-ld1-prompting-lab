# Lab brief: prompting and checking AI output

You work at **Malnad Bean Co.** (read [`../company/README.md`](../company/README.md) first, 2 minutes). Colleagues keep getting weak answers from Claude, and some are pasting things they shouldn't. Your job today is to fix both.

Write your Task 1 rewrites on the **review website** (the facilitator shares the link in class), so you get feedback while you work. Run them in your own Claude account. Copy [`0-submission-template.md`](0-submission-template.md) into a Google Doc and fill it in as you go.

## Task 1 (core, about 25 min): rewrite 10 broken prompts

Open [`task-1a-broken-prompts.md`](task-1a-broken-prompts.md). Rewrite **at least 6** of the 10 prompts (all 10 if you have time). For each one:

1. Rewrite it with any prompting technique you like. If you're not sure where to start, use **Task → Context → Input → Constraints → Output → Check** or **RCTCF** (Role, Context, Task, Constraints, Format). Both are explained in [`task-1a-broken-prompts.md`](task-1a-broken-prompts.md), with other techniques to try.
2. Where the prompt needs real data, use a placeholder like `[PASTE EMAIL HERE]` or `[DATE]`. Don't invent details the situation doesn't give.
3. Never put names or phone numbers into a prompt. Use `[CUSTOMER_1]` for customers, and a role ("the Head of Finance") for staff: the AI use policy treats staff names as Amber too (only the team heads in the company profile are an exception), and a role keeps the prompt reusable.

Then run **at least 3** of your rewrites in Claude and note whether the answer got better.

**Facilitator review:** press **Submit for review** when a rewrite is ready, best one first, then keep working. The facilitator sees a prompt only after you submit it. Feedback appears on the same page.

**AI review (5 min):** on the website, press **Copy all for AI review**, then paste into a new Claude chat. (Or paste [`task-1b-ai-review-prompt.md`](task-1b-ai-review-prompt.md) and your rewrites yourself.) Copy the score table and the 3 improvements into your submission. Fix one prompt using the feedback.

## Task 2 (core, about 15 min): safe, redact or never paste

Read sections 2 and 4 of the [AI use policy](../company/ai-use-policy.md). Then, for each of the 15 snippets in [`task-2-snippets.md`](task-2-snippets.md):

1. Give it a colour: **Green** (safe), **Amber** (redact first) or **Red** (never paste).
2. Write the policy rule that decides it, for example "2, Red: password".
3. For every Amber snippet, write the redacted version you would paste.

Do this one **yourself, without Claude**. That's the point: you are the check.

## Stretch (10 min or more): catch Claude out

1. Open a new chat in Claude and upload [`task-stretch-a-briefing-note.md`](task-stretch-a-briefing-note.md).
2. Ask the 8 questions in [`task-stretch-b-trap-questions.md`](task-stretch-b-trap-questions.md), one at a time, exactly as written.
3. For each answer, decide: **Correct**, **Wrong** or **Partly right**.
4. Prove it: quote the line from the briefing note that settles it. If the note doesn't contain the answer, the right answer is "not in the note".

Some of Claude's answers will be fine. Your marks come from the proof, not from catching Claude out.

## Before you submit

Answer the three explain-back questions at the end of the template. Short answers are fine.
