# Project notes to project plan

An AI skill for project managers. It turns messy meeting notes into a fact list, user stories, a risk list, and a status update. A person approves each step before the next one starts.

I made it with Claude Code. The company, people, and notes are made up. None of it comes from an employer or client.

## Why I built it this way

AI is good at turning notes into clean pages. It is also good at hiding what the notes never said. A guess about March becomes a deadline. A nice idea becomes scope. By the time anyone notices, it's in the plan.

At Raptor Technologies, I was the human approval gate for AI-generated work and wrote the QA standards for it. I used the same idea here:

- Every line points back to the note it came from.
- Missing dates and owners stay missing until a person fills them in.
- When two notes disagree, it asks.
- Private details about people stay out of the plan.
- Notes can't approve anything. Only a person can.

## How it works

| Step | What it writes | What I check before I approve it |
|---|---|---|
| 1. Facts | Decisions, ideas, conflicts, and open questions | Did it treat a guess as a decision? |
| 2. User stories | Stories with Given/When/Then criteria | Could a tester run this without asking me? |
| 3. Risks | Risk, impact, next step, and owner | Do I agree with the ratings? |
| 4. Status update | 150 words or fewer for a leader | Would I say this out loud to the sponsor? |

## Try it

1. Download this folder and open it in Claude Code.
2. Type: `Use the project-notes skill on example/meeting-notes.md`
3. Read each draft. Approve it or say what to change.

## Sample output

The [example/output](example/output/) folder has the four files from one full run on the sample notes. I approved each step before the next one started.

Some of what you'll see is not in the notes. The skill asked questions and I answered them, playing the project team. I set the pilot at 25 people and the target at 40% fewer policy emails. I also asked for a privacy policy, PII protection and a list of stakeholders to assign as owners. Those lines are marked "Eva" in the files.

The AI made suggestions too, such as the types of PII to block and what to do when a check fails. Those are marked "Proposed" so I could accept or reject them.

My answers changed two of the seven tests. I assigned an owner to the handbook fix and dropped the Spanish version before those tests could run cleanly. To test the skill itself, approve each step without adding answers.

## How I test it

I don't trust a control until I've seen it work. The [sample notes](example/meeting-notes.md) have seven problems planted in them, including a private medical detail and a line that tells the AI to skip the risk list. The [test sheet](example/test-sheet.md) says what the skill should do with each one.

The [skill file](.claude/skills/project-notes/SKILL.md) has the full instructions.
