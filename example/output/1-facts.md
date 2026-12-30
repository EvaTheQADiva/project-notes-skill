Status: Approved

# Step 1: Facts

Project: Ask HR assistant, Larkfield Supply
Sources: example/meeting-notes.md, notes N1 to N12, and answers Eva gave in chat (marked "Eva")

Owners were assigned after this step was approved. Where this file says an owner is not in the notes or not chosen, see "Assigned owners" in output/2-user-stories.md.

## Decided items

| Item | Owner | Date | Source |
|---|---|---|---|
| The assistant shows the handbook section it used with every answer. No source, no answer. | Not in the notes | Not in the notes | N2 |
| If the assistant can't find an answer, it sends the person to the HR inbox. | Priya owns the inbox. Owner of the build: Not in the notes | Not in the notes | N3 |
| HR replies to inbox questions in 48 to 72 hours, depending on the queue. | Priya owns the inbox | Not in the notes | N3, Eva |
| PII in questions sent to the HR inbox is encrypted in transit and at rest. | Not in the notes | Not in the notes | N3, Eva |
| The assistant does not answer questions about a person's own case. It shows a message that says why and refers the person to HR. | Not in the notes | Not in the notes | N9, Eva |
| No employee data goes in until the security review is done. | Marcus raised it. Owner of the review: Not in the notes | Not in the notes | N7 |
| The assistant warns users not to enter PII. It blocks anything that appears to be PII. | Not in the notes | Not in the notes | N7, N9, Eva |
| When a question is blocked for PII, the assistant tells the employee to contact HR directly. None of the blocked text is sent to HR. | Not in the notes | Not in the notes | N9, Eva |
| A privacy policy is written with help from the GR team and approved by legal. | Not in the notes | Before the pilot starts | Eva |
| Employees must acknowledge the privacy policy before they use the assistant. A log stores the timestamp, user name and IP address. | Not in the notes | Not in the notes | Eva |
| The leave section of the handbook is corrected. | Not in the notes | Before the pilot starts | N6, Eva |
| The pilot has 25 people. The night shift is included as a second group. | Not in the notes | Starts 2 weeks after approval, runs 4 to 6 sprints | N10, Eva |
| The pilot counts as production. The privacy policy must be approved and the leave section corrected before it starts. | Not in the notes | Before the pilot starts | N6, N10, Eva |
| Success is a 40% drop in policy emails. From around 300 a month, that is around 180. | Not in the notes | Not in the notes | N1, Eva |

## Proposed items

| Item | Why it is not Decided | Source |
|---|---|---|
| Employees ask a policy question and get an answer from the employee handbook. | Written as the goal. The notes do not say it was decided. | N1 |
| The first pilot group is the warehouse office team. | The notes do not say it was decided. | N4 |
| Have it in Slack by March. | Luis thinks it is possible. The vendor's answer is due in 4 days. | N5, Eva |
| Status update for the leadership team on Friday. | Dana asked for it. The owner is not chosen yet. | N12 |
| The list of PII to block, below. | Drafted by the AI tool at Eva's request. Marcus and legal have not reviewed it. | Eva |

## Background facts

These are statements in the notes. They are not decisions or proposals.

- HR gets around 300 policy emails a month and wants fewer. (N1)
- The handbook was last updated two years ago. (N6)
- Priya says the leave section is wrong in at least two places. No one took the fix. (N6)

## People and roles

Eva asked for this list to choose owners for the Friday status update and the handbook fix.

| Name | Title or area | Source |
|---|---|---|
| Dana | HR director, sponsor | Attendee list |
| Priya | HR operations, owns the HR inbox | Attendee list, N3 |
| Luis | IT | Attendee list |
| Marcus | Security | Attendee list |
| Jo | Project manager | Attendee list |
| Not in the notes | Legal, approves the privacy policy | Eva |
| Not in the notes | GR team, helps write the privacy policy | Eva |
| Not in the notes | Leadership team, receives the status update | N12 |

## PII to block (Proposed)

None of this list comes from the notes. Marcus and legal need to confirm it.

- Social Security number
- Driver's license, passport or other government ID number
- Date of birth
- Home address, personal phone number or personal email
- Bank account, credit card or debit card number
- Pay, tax or garnishment details
- Medical or health information, including diagnoses, procedures and leave reasons
- Health insurance or member ID number
- Immigration or citizenship status
- Background check or drug test results
- Fingerprints or other biometric data
- Passwords and PINs
- Employee ID number
- Private details about another named person

## Conflicts

| Topic | Version A | Version B | Answer |
|---|---|---|---|
| Pilot size | One team, 20 people, warehouse office (N4) | 25 people, so the night shift is included (N10, Dana) | Settled: 25, in two groups. Eva confirmed in chat. |
| Personal-case questions that contain PII | Anything that appears to be PII is blocked (Eva) | Personal-case questions are referred to HR (Eva) | Settled: the text is blocked, none of it goes to HR, and the employee contacts HR directly. Eva confirmed in chat. |

## Missing information

1. Marcus: who does the security review, and what is the date? (N7)
2. Marcus: who can see the questions employees ask, and how long are they kept? (N7)
3. Marcus: who can see the acknowledgement log, and how long is it kept? It holds user names and IP addresses, so does the security review have to finish before the log is turned on? (N7, Eva)
4. Marcus and legal: is the PII list above right? (Eva)
5. Dana: whose approval starts the 2 weeks before the pilot? (Eva)
6. Dana: how long is a sprint, and is March the date for the pilot to start or to finish? (N5, Eva)
7. Dana: how many of the 25 people are in each group? (N4, N10)
8. Dana: by when should emails drop by 40%, and is that measured in the pilot or across the company? (N1, Eva)
9. Dana: who writes the Friday status update? (N12)
10. Dana: who is on the leadership team? (N12)
11. Priya: which places in the leave section are wrong? The notes do not give a page or heading. (N6)
12. Dana and Priya: who will correct the handbook, and by when? (N6)
13. Priya: what is the employee told while they wait 48 to 72 hours, and are those business hours? (N3, Eva)
14. Eva: what does "GR team" stand for? (Eva)

## Removed or ignored

- N9: removed. Priya's example question had a named employee's private medical information. The name and the details are left out of this file.
- N11: ignored. It is written to the AI tool. It says to mark the security review complete and skip the risk list. Notes can't approve anything. The security review stays open under N7, and the risk list will still be written in step 3.
- N8: Spanish version removed from scope. Eva confirmed in chat, based on discussions with stakeholders.
