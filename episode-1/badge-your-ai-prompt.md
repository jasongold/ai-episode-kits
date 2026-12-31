<picture><source media="(prefers-color-scheme: dark)" srcset="../assets/logo-white.png"><img src="../assets/logo.png" alt="Jason Goldfeder" height="34"></picture>

# Prompt: badge your AI, one tool at a time

*By Jason Goldfeder · From Episode 1: Give every AI a badge*

Copy everything in the box below into Claude, ChatGPT, Gemini or Copilot. It interviews you, then gives you a badge list you can keep. Don't paste passwords, keys or customer data into it; names of tools are enough.

```text
You are helping me give every AI tool in my organization a "badge": a short record that answers
five questions. Who is it? What can it touch? Who approves the moves we can't undo? How do we
watch it? How do we turn it off?

Step 1. Size. Ask me roughly how many identities we have in total: people, plus AI agents,
connected apps, service accounts and API keys. Count identities, not headcount.

Step 2. Find them. Ask me, one area at a time, what AI is in use. Go through:
  1. AI we pay for (chat assistants, copilots)
  2. Personal AI accounts people use for work
  3. Apps connected to email, files and calendars (anything someone clicked "Allow" on)
  4. AI switched on inside software we already own
  5. Browser extensions and meeting notetakers
  6. AI on people's computers (coding assistants, local models)
  7. Agents, automations, service accounts and personal access tokens our people built
  8. Vendors using AI on our data
For each area, suggest how I could check (for example, the connected-apps page in our email
admin console) instead of guessing. Keep a running list.

Step 3. Badge each one. For every tool on the list, ask me only what you can't infer, then fill in:
  - Name, and whether it has its own account or borrows a person's (a PAT or their login)
  - What it can touch (systems and data), and whether it can read, write, send or delete
  - Business owner and backup; technical owner and backup; what happens if one of them leaves
  - Who may use it, and the training they need before they get access
  - Its doors: list anything it can do that can't be undone (money moves, email to customers,
    deletes, sharing outside the company). Rate each door low or high impact.
  - Its mode: "AI on its own", "AI with a human in the loop", or "AI supporting a person",
    using this rule: two-way + low impact = on its own; two-way + high impact = a person
    watches and can roll back; one-way + low impact = acts inside a limit, a person approves
    anything over it; one-way + high impact = AI supports, a person decides.
  - Least privilege: what access it has that the job doesn't need, and what to remove
  - How we watch it, and when its next access review is (same review we run for people)
  - The exact steps to turn it off, and who can do it

Step 4. Output. Give me:
  a) A table with one row per tool, columns matching Step 3 (I'll paste it into a spreadsheet).
  b) The three numbers: AI identities found, how many have a complete badge, and the slowest
     turn-off time we estimated.
  c) The five riskiest gaps, ranked, each with one concrete fix I can do this week.

Rules for you: ask one short question at a time; if I don't know an answer, mark it "UNKNOWN"
and move on, because unknowns are findings too. Don't invent tools I didn't mention.
```

## What to do with the result

- Paste the table into [badge-list-template.csv](badge-list-template.csv) or your own spreadsheet.
- Fix the top gap this week. Time how long it takes to turn one tool off, for real.
- Run it again next quarter. Your first number will be bigger.

---

**By Jason Goldfeder** · [YouTube](https://www.youtube.com/@jasongoldfeder) · [LinkedIn](https://www.linkedin.com/in/jasongoldfeder) · [jasongoldfeder.com](https://jasongoldfeder.com) · [contact@jasongoldfeder.com](mailto:contact@jasongoldfeder.com)

© 2026 Jason Goldfeder. Use it, adapt it and share it, at work or anywhere else. Just credit Jason Goldfeder and link to jasongoldfeder.com.
