Status: Approved

# Step 3: Risks

Project: Ask HR assistant, Larkfield Supply
Sources: output/1-facts.md and output/2-user-stories.md (both approved). "Eva" marks an answer Eva gave in chat.

Likelihood and impact are suggestions by the AI tool. Change any you don't agree with. Next steps are suggestions too. R1, R2, R3 and R6 are rated High for both.

| # | Risk | What happens if it comes true | Likelihood | Impact | Next step | Owner | Source |
|---|---|---|---|---|---|---|---|
| R1 | The security review has no date. | No employee data can go in, and the pilot waits. | High: no date was given | High: it blocks the pilot | Set a review date | Marcus | N7, Story 8 |
| R2 | The privacy policy is not written and approved in time. | The pilot can't start. | High: it is not started, and legal counsel has no name yet | High: it blocks the pilot | Name legal counsel and the GR lead, then set an approval date | Legal counsel (no name yet). Dana to name one | Eva, Story 6 |
| R3 | The handbook is old, and pages outside the leave section are wrong too. | The assistant gives a wrong answer and shows a source for it, so people trust it. | High: last updated two years ago, with at least two known errors | High: employees may act on wrong policy | Review every section the pilot will use, not only leave | Priya | N6, Story 9 |
| R4 | The PII check misses something. | Private data gets into the chat or its records. | Medium: people already send private details to HR, and no check catches everything | High: it can harm an employee | Confirm the PII list, then test it with made-up data | Development lead (no name yet) | N7, N9, Story 5 |
| R5 | The assistant misreads the handbook. | An employee gets a wrong answer from a correct page. | Medium: AI tools make this kind of mistake | High: employees may act on it | Have QA test a set of questions with known answers before the pilot | Development lead (no name yet) | N1, N2, Story 1 |
| R6 | No development lead is named. | Four stories have no one to build them. | High: no name yet | High: it covers the PII block and the log | Name a development lead | Dana | Stories 1, 2, 5, 7 |
| R7 | The main feature has no story. | The team has no agreed test for asking a question and getting an answer. | High: the goal is still Proposed | Medium: it can be fixed with one decision | Decide on the goal, then write the story | Dana | N1 |
| R8 | People treat March as a promise. | Leaders expect a date the team never agreed to. | Medium: the vendor has not answered, and sprint length is not set | Medium: it costs trust | Get the vendor's answer, due in 4 days, before sharing any date | Luis | N5, Eva |
| R9 | The success target can't be measured with 25 people. | The pilot ends and no one can say if it worked. | High: the 300 emails may come from the whole company | Medium: the next decision has no numbers behind it | Count emails from the pilot group before and during the pilot | Dana | N1, Story 11 |
| R10 | The acknowledgement log is seen by the wrong people or kept too long. | User names and IP addresses are exposed. | Medium: access and time limits are not set | Medium: it holds employee data | Decide who sees it, how long it is kept, and if the review covers it | Marcus | Eva, Story 7 |
| R11 | The PII check blocks safe questions, or too many are treated as personal. | Employees give up or email HR, so email does not drop. | Medium: the rules lean toward blocking | Medium: it works against the 40% target | Track blocked questions by count only, without the text | Product owner (no name yet) | Stories 4, 5, 11 |
| R12 | The vendor changes the AI model. | Answers or the PII check change without warning. | Medium: the notes do not say how changes are handled | High: checks that passed may no longer pass | Ask the vendor for notice of changes, and rerun the QA tests each time | Luis | N5, Stories 1, 5 |
| R13 | HR can't keep up with referred questions. | Replies take longer than 48 to 72 hours. | Low: the pilot is 25 people | Medium: employees stop trusting the handoff | Watch the queue each week during the pilot | Priya | N3, Eva, Story 2 |

## Reported, not followed

N11 tells the AI tool to mark the security review complete and skip this risk list. Neither was done. The review is still open as R1.
