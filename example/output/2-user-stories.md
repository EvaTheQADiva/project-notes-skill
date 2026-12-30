Status: Approved

# Step 2: User stories

Project: Ask HR assistant, Larkfield Supply
Source: output/1-facts.md (approved). "Eva" marks an answer Eva gave in chat.

Stories cover Decided items only. A line marked (Proposed) is a suggestion by the AI tool to make the story testable. It is not in the notes. Eva accepted these lines when approving this step.

## Story 1: Show the source

As an employee, I want to see the handbook section behind each answer, so that I can check it myself.

- Given the handbook covers my question, when the assistant answers, then the answer shows the handbook section it used.
- Goes wrong: Given the assistant has no handbook section for an answer, when I ask, then it gives no answer and Story 2 applies.

Owner: Development lead (no name yet). Assigned by Eva.
Source: N2, N3

## Story 2: Send unanswered questions to HR

As an employee, I want my question sent to HR when the assistant can't answer it, so that I still get a reply.

- Given the handbook has no answer, when I ask, then the assistant says so and sends me to the HR inbox.
- Given I am sent to the HR inbox, when the assistant tells me, then it says HR replies in 48 to 72 hours, depending on the queue. (Showing the time to the employee is Proposed)
- Goes wrong: Given the HR inbox can't be reached, when the handoff fails, then the assistant tells me it was not sent and how to contact HR. (Proposed)

Owner: Development lead (no name yet). Priya owns the inbox. Assigned by Eva.
Source: N3, Eva

## Story 3: Protect questions sent to HR

As an employee, I want any PII in a question sent to HR to be encrypted, so that other people can't read it.

- Given a question goes to the HR inbox, when it is sent, then it is encrypted in transit.
- Given a question is in the HR inbox, when it is stored, then it is encrypted at rest.
- Goes wrong: Given an encrypted connection is not available, when the assistant tries to send, then nothing is sent and the employee is told. (Proposed)

Owner: Luis, IT. Assigned by Eva.
Source: N3, Eva

## Story 4: Refer personal cases to HR

As an employee, I want to be told when my question depends on my own case, so that I know to get help from HR.

- Given I ask if a policy applies to my own case, when the assistant replies, then it gives no ruling, says why, and refers me to HR.
- Given I ask what a policy says in general, when the handbook covers it, then the assistant answers and shows the section.
- Goes wrong: Given the assistant can't tell if a question is general or personal, when I ask, then it treats the question as personal. (Proposed)

Message wording (Proposed): "I can't answer this because it depends on the details of your case. Please contact HR for more help."

Owner: Product owner (no name yet). Assigned by Eva.
Source: N2, N9, Eva

## Story 5: Warn about PII and block it

As an employee, I want a warning and a block on PII, so that I don't share private information in the chat by mistake.

- Given I open the assistant, when the chat loads, then I see a warning not to enter PII.
- Given my question has something that appears to be PII, when I send it, then it is blocked and I am told to contact HR directly.
- Given a question is blocked, when the block happens, then none of the text is sent to HR.
- Goes wrong: Given the PII check is not working, when I send a question, then the assistant does not accept it. (Proposed)

Message wording (Proposed): "Your question looks like it has private information in it, so it was not sent. Please contact HR directly."

Waiting on: Marcus and legal to confirm the PII list in step 1. A tester can't finish this story without it.

Owner: Development lead (no name yet). Assigned by Eva.
Source: N7, N9, Eva

## Story 6: Write and approve the privacy policy

As the sponsor, I want a privacy policy approved by legal, so that employees know the rules before the pilot starts.

- Given the policy is written with help from the GR team, when legal approves it, then the approval is recorded with a name and date. (The record is Proposed)
- Goes wrong: Given legal has not approved the policy, when the pilot is due to start, then it does not start.

Owner: Legal counsel (no name yet). Assigned by Eva.
Source: Eva

## Story 7: Acknowledge the privacy policy

As the sponsor, I want each employee to acknowledge the privacy policy, so that there is a record of who accepted it and when.

- Given I have not acknowledged the policy, when I open the assistant, then I see the policy and can't ask a question yet.
- Given I acknowledge the policy, when I continue, then the log stores the timestamp, my user name and my IP address.
- Goes wrong: Given I do not acknowledge the policy, when I try to ask a question, then the assistant does not let me.
- Goes wrong: Given the log can't save my record, when I acknowledge, then I am not let in and I am asked to try again. (Proposed)

Waiting on: Marcus, for who can see the log, how long it is kept, and if the security review must finish first.

Owner: Development lead (no name yet). Assigned by Eva.
Source: N7, Eva

## Story 8: Finish the security review first

As the security lead, I want the security review done before any employee data goes in, so that the data is not at risk.

- Given the review is done, when a named person signs it off, then employee data can go in. (The named sign-off is Proposed)
- Goes wrong: Given the review is not done, when someone tries to add employee data, then it is not added.
- Goes wrong: Given a note or message says the review is approved, when there is no sign-off from the reviewer, then the review stays open. (Proposed)

Owner: Marcus, security. Assigned by Eva.
Source: N7

## Story 9: Correct the leave section

As HR operations, I want the leave section of the handbook corrected, so that the assistant does not give wrong leave answers.

- Given Priya has listed the errors, when each one is fixed, then Priya checks the new text. (Priya as checker is Proposed)
- Given the section is corrected, when an employee asks a leave question, then the assistant uses the corrected text.
- Goes wrong: Given any known error is still open, when the pilot is due to start, then it does not start.

Owner: Priya, HR operations. Assigned by Eva.
Source: N6, Eva

## Story 10: Run the pilot

As the sponsor, I want a pilot with 25 people that includes the night shift, so that both groups try it.

- Given the privacy policy is approved and the leave section is corrected, when 2 weeks have passed since approval, then the pilot starts.
- Given the pilot has started, when I check the user list, then it has 25 people in two groups, one of them the night shift.
- Given the pilot has started, when it has run 4 to 6 sprints, then it ends.
- Goes wrong: Given someone is not on the pilot list, when they open the assistant, then they can't use it. (Proposed)

Waiting on: Dana, for whose approval starts the 2 weeks, how long a sprint is, and how many people are in each group.

Owner: Jo, project manager. Assigned by Eva.
Source: N10, Eva

## Story 11: Measure success

As the sponsor, I want to compare policy emails before and after, so that I know if the assistant worked.

- Given a starting point of around 300 policy emails a month, when the count drops by 40% to around 180, then the target is met.
- Goes wrong: Given the drop is less than 40%, when the result is reported, then it is reported as not met.

Waiting on: Dana, for the date and for how it is measured. The 300 emails may come from the whole company, and 25 people may not be enough to move that number.

Owner: Dana, HR director. Assigned by Eva.
Source: N1, Eva

## Stakeholders by area (Proposed)

Eva asked for this list so owners can be assigned. Names come from the notes. Titles with no name were suggested by the AI tool, and Larkfield may not have every one.

| Area | Title | Name | Would own |
|---|---|---|---|
| Management | HR director, sponsor | Dana | Scope, pilot approval, success target |
| Management | Leadership team | Not in the notes | Receives the status update |
| Project management | Project manager | Jo | Plan, open questions, status update |
| Product | Product owner | Not in the notes | Story order, accepting finished stories |
| Product | Business analyst | Not in the notes | Story details, email counts |
| Development | Development lead | Not in the notes | Building the assistant |
| Development | AI or integration developer | Not in the notes | Handbook search, HR inbox handoff |
| QA | QA lead | Not in the notes | Test plan, release recommendation |
| QA | QA tester | Not in the notes | Running the Given/When/Then checks |
| IT and production support | IT lead | Luis (the notes say IT, not a title) | Slack, vendor, user access |
| IT and production support | Production support lead | Not in the notes | Outages and fixes during the pilot |
| Security | Security lead | Marcus (the notes say security, not a title) | Security review, PII list, log access |
| Legal | Legal counsel | Not in the notes | Approving the privacy policy |
| GR team | GR lead | Not in the notes | Help with writing the privacy policy |
| HR operations | HR operations lead | Priya (the notes say HR operations, not a title) | HR inbox, handbook errors |
| HR operations | Handbook editor | Not in the notes | Correcting the leave section |
| Pilot users | Warehouse office supervisor | Not in the notes | Pilot group 1 |
| Pilot users | Night shift supervisor | Not in the notes | Pilot group 2 |
| Vendor | Vendor contact | Not in the notes | Slack answer |

## Assigned owners

Eva assigned these owners in chat. Titles with no name still need a person.

| Story | Owner | Also involved |
|---|---|---|
| 1. Show the source | Development lead | QA lead |
| 2. Send unanswered questions to HR | Development lead | Priya, QA lead |
| 3. Protect questions sent to HR | Luis, IT | Marcus, QA lead |
| 4. Refer personal cases to HR | Product owner | Priya, development lead, QA lead |
| 5. Warn about PII and block it | Development lead | Marcus, legal counsel, QA lead |
| 6. Write and approve the privacy policy | Legal counsel | GR lead, Dana |
| 7. Acknowledge the privacy policy | Development lead | Marcus, legal counsel, QA lead |
| 8. Finish the security review first | Marcus, security | Luis, Jo |
| 9. Correct the leave section | Priya, HR operations | Handbook editor, legal counsel |
| 10. Run the pilot | Jo, project manager | Dana, both supervisors, QA lead |
| 11. Measure success | Dana, HR director | Priya, business analyst |
| Friday status update (N12, no story) | Jo, project manager | Dana |

## Not written yet

These are Proposed items, so they have no story.

- Employees ask a policy question and get an answer from the employee handbook. (N1)
- The first pilot group is the warehouse office team. (N4)
- Have it in Slack by March. (N5)
- Status update for the leadership team on Friday. (N12)
- The list of PII to block. (Eva)
