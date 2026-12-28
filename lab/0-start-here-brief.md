# Lab brief: prompting and checking AI output

You work at **Malnad Bean Co.** (read [`../company/README.md`](../company/README.md) first, 2 minutes). Colleagues keep getting weak answers from Claude, and some are pasting things they shouldn't. Your job today is to fix both.

## Set up (5 min)

1. Download this repo: **Code → Download ZIP**, then unzip it.
2. In Claude, create a **Project** called "Malnad lab" and upload **all the files in the `company` folder** to it. Claude then knows the company in every chat you start in that Project. (No Projects in your account? Upload the same files at the start of each new chat.)
3. Copy [`0-submission-template.md`](0-submission-template.md) into a Google Doc.
4. Open the **review website** from the link your facilitator shares, and join with your name and a 4-digit PIN.

The company files tell Claude to run the prompts you write, but not to write them for you. That part is your practice, so leave those notes in the files.

## Task 1 (core, about 25 min): rewrite 10 broken prompts

Open [`task-1a-broken-prompts.md`](task-1a-broken-prompts.md). Rewrite **at least 6** of the 10 prompts (all 10 if you have time). For each one:

1. Rewrite it with any prompting technique you like. If you're not sure where to start, use **Task → Context → Input → Constraints → Output → Check** or **RCTCF** (Role, Context, Task, Constraints, Format). Both are explained in [`task-1a-broken-prompts.md`](task-1a-broken-prompts.md), with other techniques to try.
2. Where the prompt needs real data, use a placeholder like `[PASTE EMAIL HERE]` or `[DATE]`. Don't invent details the situation doesn't give.
3. Never put names or phone numbers into a prompt. Use `[CUSTOMER_1]` for customers, and a role ("the Head of Finance") for staff: the AI use policy treats staff names as Amber too (only the team heads in the company profile are an exception), and a role keeps the prompt reusable.

For each prompt, follow these steps:

1. **Write** your prompt.
2. **Run** it in a new chat inside your Claude Project.
3. **Copy the same prompt** into the review website and press **Submit for review**. Paste only the prompt there, not Claude's answer.
4. **Copy the same prompt and Claude's answer** into your Google Doc, and note whether the answer got better.

Your facilitator's feedback appears on the website. If you improve a prompt, run it again, press **Submit again**, and update your Google Doc.

**AI review (5 min):** on the website, press **Copy all for AI review**, then paste into a new Claude chat. (Or paste [`task-1b-ai-review-prompt.md`](task-1b-ai-review-prompt.md) and your rewrites yourself.) Copy the score table and the 3 improvements into your submission. Fix one prompt using the feedback.

## Task 2: safe, redact or never paste (together in class)

Your facilitator leads this one as a discussion, so there is nothing to submit. When it starts, open [`task-2-snippets.md`](task-2-snippets.md) and sections 2 and 4 of the [AI use policy](../company/ai-use-policy.md), and be ready to say:

1. Which colour each snippet is: **Green** (safe), **Amber** (redact first) or **Red** (never paste).
2. Which rule in the policy decides it.
3. For Amber, what you would paste instead.

Decide **yourself, without Claude**. That's the point: you are the check.

## Stretch (10 min or more): catch Claude out

1. Open a new chat in Claude and upload [`task-stretch-a-briefing-note.md`](task-stretch-a-briefing-note.md).
2. Ask the 8 questions in [`task-stretch-b-trap-questions.md`](task-stretch-b-trap-questions.md), one at a time, exactly as written.
3. For each answer, decide: **Correct**, **Wrong** or **Partly right**.
4. Prove it: quote the line from the briefing note that settles it. If the note doesn't contain the answer, the right answer is "not in the note".

Some of Claude's answers will be fine. Your marks come from the proof, not from catching Claude out.

## Before you submit

Answer the three explain-back questions at the end of the template. Short answers are fine.
