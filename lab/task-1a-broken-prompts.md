# Task 1: 10 broken prompts

Each colleague wrote a prompt and got a weak answer. Rewrite each one so that it fixes what went wrong.

**Use any prompting technique you like.** You can mix them, and use different ones for different prompts. The two patterns below are good general habits, not rules. You're judged on whether the prompt works, not on which pattern or labels you used.

## Two good starting points

**Task → Context → Input → Constraints → Output → Check**

| Part | Ask yourself |
|---|---|
| Task | What exactly should Claude do? Start with a verb. |
| Context | Who is asking, for whom, and why? What does Claude need to know about Malnad? |
| Input | What material is Claude working from? Paste it or use a placeholder. |
| Constraints | Length, tone, language, what to avoid, what not to invent. |
| Output | The exact format: table, bullets, email with subject line, word limit. |
| Check | How Claude should check itself, or what it should flag for you to verify. |

**RCTCF: Role → Context → Task → Constraints → Format**

| Part | Ask yourself |
|---|---|
| Role | Who should Claude act as? Be specific: "a patient Google Sheets tutor", not "an expert". |
| Context | Who is it for, and why? What are the facts? |
| Task | What exactly should Claude do? |
| Constraints | Length, tone, what to avoid, what not to invent. |
| Format | The exact shape of the answer. |

RCTCF has no separate place for your material or for checking, so add those lines when the prompt needs them.

## Other techniques you can use

| Technique | What you do | Helps when |
|---|---|---|
| Few-shot | Show 1 to 3 examples of what you want | A tone or format is hard to describe |
| Step by step (chain of thought) | Ask Claude to work through the steps before it answers | There are numbers or several causes to work out |
| Prompt chaining | Split the job into 2 or 3 prompts, and check each answer before the next | The job is long, or one mistake would spoil the rest |
| Self-critique | Ask Claude to check its draft against your rules, then fix it | The answer goes to a customer or an investor |
| Ask me first | Ask Claude to question you before it starts | You're not sure what information is missing |

If you use prompt chaining, write all the prompts in one box as "Prompt A", "Prompt B" and so on.

---

### 1. Customer support: an angry customer

**Situation:** A customer ordered House Blend 250 g as whole beans and received it ground. They are upset and want a replacement before the weekend.
**Prompt as written:** `reply to this angry customer`
**What went wrong:** The reply was long and generic, promised a refund instead of a replacement, and gave a delivery date nobody had checked.

### 2. Marketing: a launch post

**Situation:** Malnad is launching drip bags (pack of 10, ₹350) for office workers.
**Prompt as written:** `write a post about our new coffee`
**What went wrong:** The post was for the wrong product, sounded like any coffee brand, and had no price or call to action.

### 3. Finance: a long email thread

**Situation:** Meera has a 6-page email thread with a packaging vendor about a disputed invoice. She wants to know what was agreed and what is still open.
**Prompt as written:** `summarise this`
**What went wrong:** The summary retold the thread in order and missed the two open items.

### 4. HR: a job description

**Situation:** The Hassan roastery needs an Assistant Roaster: 2+ years in food production, a night-shift rotation, Kannada preferred.
**Prompt as written:** `make a job description for a roaster`
**What went wrong:** It described a senior head roaster in a café, with a US-style salary section.

### 5. Sales: an email to cafés

**Situation:** Arjun wants to offer new cafés in Mangaluru a free 1 kg sample of Espresso Roast with their first B2B order.
**Prompt as written:** `write an email to cafes`
**What went wrong:** The email had no offer, no city, no next step, and it ran to 400 words.

### 6. Operations: late deliveries

**Situation:** Vikram has a spreadsheet of last month's 600 website orders, with the order date, the dispatch date, the courier and the delivered date.
**Prompt as written:** `why are deliveries late`
**What went wrong:** Claude made up general reasons (weather, festivals), because it had no data.

### 7. CEO's office: polish a paragraph

**Situation:** Ananya's paragraph for the quarterly investor update reads well but is 180 words long, and she wants it under 80. The numbers must not change.
**Prompt as written:** `make this better`
**What went wrong:** Claude rewrote it in a salesy tone and rounded ₹38.4 crore to "nearly ₹40 crore".

### 8. Support lead: fewer refunds

**Situation:** Farah sees refunds rising, mostly "wrong grind" and "damaged pack". She has the refund log for the last quarter.
**Prompt as written:** `give me ideas to reduce refunds`
**What went wrong:** She got 15 generic ideas with no link to the two main causes, and no way to rank them.

### 9. Field sales: translate a leaflet

**Situation:** A product leaflet needs to go into Kannada for café owners in Hassan district.
**Prompt as written:** `translate to Kannada`
**What went wrong:** The Kannada was formal and bookish. Prices and product names were translated when they should have stayed as they were.

### 10. You: learn a new tool

**Situation:** You have never used pivot tables in Google Sheets, and you need one for next week's sales review.
**Prompt as written:** `teach me pivot tables`
**What went wrong:** You got a long lecture about Excel, not Google Sheets, with no practice and no check of whether you understood.
