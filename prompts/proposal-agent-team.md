# Prompt: research proposal with an AI-detection check, run by an agent team

Paste everything below the line into Claude Code.

---

Step 0. Install the knowledge skill first, then read it.
Windows:
git clone https://github.com/sadiqqueen/Sadeqs-claude "$HOME\.claude\skills\sadeqs-claude"
Mac or Linux:
git clone https://github.com/sadiqqueen/Sadeqs-claude ~/.claude/skills/sadeqs-claude
(If that folder already exists, run git pull inside it instead.)
Read SKILL.md, then references/multi-agent.md and references/agent-lessons.md, and the other reference files that fit each part below. Every agent you start must read SKILL.md too: put its path in each agent's brief.

Step 1. Before any work, ask me these in one message and wait for my answers:
1. My proposal file (the course template I filled in): I can attach it, or give its name. If I give a name, search my computer for it (Desktop, Documents, Downloads first), show me the full path you found and ask me to confirm it is the right file.
2. My fuller main proposal, the source of all facts: same as above, attached or by name, then search and confirm.
3. The name I want for the new version (default: "<my file name> (Version N).docx", saved next to my original).
4. Ask me to turn on auto mode in Claude Code, so the long run is not stopped by permission questions. Tell me where to switch it on.
5. Ask me to install the Claude in Chrome extension and connect it, because the AI-detection test runs on zerogpt.com in Chrome. Give me the steps, and check that it is connected before Part 2.
6. Ask me if I want a short explanation of how agentic AI teams work (a lead agent, specialist agents, rounds, a fact checker, a learning loop). If I say yes, explain it in plain words in under 200 words, using the team table below as the example, before you start.

Step 1b. "Fry me with questions"
After Step 1, and after reading both files, question me until the team has everything it needs. Do not guess anything you can ask.
- Ask in rounds of up to 5 questions. Give choices where you can (with your recommended choice first), so I can answer with a letter.
- Only ask what the files do not already answer. If a file answers it, tell me what you found and ask me to confirm.
- Cover at least:
  - The course: name, level, lecturer's rules, page or word limit, deadline, how it is marked (marks per section).
  - The template: which sections are required, which are optional, and anything the lecturer said to leave out.
  - Style: citation style (IEEE by default), English spelling (US or UK), tense for the methods (future for a proposal), first person allowed or not.
  - Facts: which document wins if my two files disagree; any study, number or reference I want added or removed.
  - Tables: which tables I want, and where.
  - AI detection: which detector my lecturer uses (ZeroGPT, Turnitin, other), the target percentage, and whether I will rewrite flagged sections myself if needed.
  - AI use: what AI tools I used and for what, so the AI-use statement is true.
  - Presentation: length in minutes, language, how many slides, images I want in it (screenshots, logos, photos), and whether I need a speaking script.
  - Delivery: where to save the files, and what time I need everything by.
- When there are no open questions left, write all my answers into a brief file (brief.md in the scratch folder), show me a short summary, and ask "Is this right?". Start the work only after I say yes.
- Every agent reads brief.md together with SKILL.md. If an agent meets a question that brief.md does not answer, it sends the question to you; you ask me, add my answer to brief.md, and tell the agents.
- If I say "stop asking", use your recommended choices, write them into brief.md marked as defaults, and start.

The agent team
You are the lead. Start 10 agents on Opus 5.5 at medium effort and lead them. Give every agent brief.md from Step 1b, plus the rules from SKILL.md, what must never change, and the output format (JSON keyed by paragraph or table-cell id). Then give each agent its own role:

| # | Role | Gives back |
|---|---|---|
| 1 | Source reader: reads my main proposal | a fact sheet: every number, study, claim and reference, with where it is |
| 2 | Tables and references | where each table goes; the citation order by first appearance; the IEEE reference list |
| 3 | Template keeper: compares my file with the course template | the list of optional parts to remove and of parts that must stay, with reasons |
| 4 | Restorer | my own original wording for every paragraph a tool or AI rewrote |
| 5 | Light edits: voice | 2 variants per flagged paragraph, one sentence changed between active and passive |
| 6 | Light edits: order | 2 variants per flagged paragraph, one clause moved |
| 7 | Light edits: detail | 2 variants per flagged paragraph, one short phrase added from the main proposal |
| 8 | Tables | 2 versions of every table, rebuilt from my own sentences, all facts kept |
| 9 | Fact checker | checks every candidate from agents 4–8 against the fact sheet; rejects any lost number, citation or changed meaning |
| 10 | Presentation | the 5-minute HTML deck and the speaking script (Part 4) |

Team rules:
- Only you test on ZeroGPT, in one Chrome tab. Agents propose; you measure, choose and build the Word file.
- No agent edits my files. Agents write only to a scratch folder you give them.
- Agents never write fresh AI paragraphs or use humanizer tools; they score 92 to 100%.
- Resume the same agents for the next round (send them the scores and the flagged paragraphs) instead of starting new ones.
- Learning loop: when you or agent 9 find a mistake, write a one-line lesson (the rule and the real case) and give it only to the agents whose work it touches, before their next round.
- Keep a log file: rounds, scores, dead ends, current best.
- Stop the rounds when 3 rounds in a row do not lower the worst score, and tell me so.

Part 2. The proposal
1. Read the sources from the main proposal (agent 1).
2. Put the tables in the correct places, where they are needed (agent 2).
3. Put the references in the correct order: IEEE style, numbered by first appearance in the text (agent 2).
4. Do not change any of my text. If something is wrong (a fact that contradicts the main proposal, a repeated paragraph, steps joined together), make the smallest fix and list it.
5. Delete the template parts marked "as needed", "recommended" or "optional", and "Other considerations". Keep only the main parts, but keep anything another section refers to (agent 3).
6. Keep the template exactly as it is: title page, header, logo, headings with their marks labels.
7. Never edit my original file. Save the result under the name I gave in Step 1, next to my original, and open it in Word.

Part 3. The AI-detection percentage
Goal: under 20% AI on ZeroGPT (zerogpt.com), tables included.
- Check the whole document, 15,000 characters per run, until every character is checked. Test the real .docx by uploading it, because the upload reads only the first 15,000 characters; then check the rest separately.
- Run every check 4 to 6 times, because ZeroGPT gives different scores for the same text. Report the worst score and the range for each part.
- If a part is over 20%: first use agent 4's restored wording, then test the light-edit variants from agents 5–8 that agent 9 passed. Keep all keywords, numbers and citations. Do not invent anything.
- If my proposal has an AI-use statement, keep it true. Do not remove it to lower the score.
- If a section still stays over 20%, make me a rewrite sheet in Word (columns: Where, Text now, Must keep, Your version) so I can write it myself.

Part 4. The presentation (agent 10)
Make a 5-minute presentation as one HTML file: about 10 slides, figures and small animations, few words, speaker notes and a clock. Every number must match the final proposal (agent 9 checks). Then give me a speaking script in Word with the time for each slide.

At the end tell me: the file names and where they are, the score table (old version against new version), what you changed, the lessons the team learned, and what I should read once.
