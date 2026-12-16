
## Deadlines

<!-- QueryToSerialize: TABLE WITHOUT ID regexreplace( regexreplace( t.text, "\\s*[📅⏳🛫➕✅]\\s*\\d{4}-\\d{2}-\\d{2}", "" ), "\\s*[^A-Za-z0-9)\\]]+$", "" ) AS "Task", dateformat(t.due, "cccc d MMMM yyyy") AS "Due" FROM "Planning/1 Year/Project Execution" FLATTEN file.tasks AS t WHERE !t.completed AND t.due AND t.due > date(today) SORT t.due ASC -->
<!-- SerializedQuery: TABLE WITHOUT ID regexreplace( regexreplace( t.text, "\\s*[📅⏳🛫➕✅]\\s*\\d{4}-\\d{2}-\\d{2}", "" ), "\\s*[^A-Za-z0-9)\\]]+$", "" ) AS "Task", dateformat(t.due, "cccc d MMMM yyyy") AS "Due" FROM "Planning/1 Year/Project Execution" FLATTEN file.tasks AS t WHERE !t.completed AND t.due AND t.due > date(today) SORT t.due ASC -->

| Task                            | Due                     |
| ------------------------------- | ----------------------- |
| Research                        | Monday 11 January 2027  |
| Planning Review                 | Monday 18 January 2027  |
| Mid Project Review              | Sunday 14 February 2027 |
| Draft Presentation              | Sunday 7 March 2027     |
| Presentation Upload             | Monday 8 March 2027     |
| End of Project Paperwork Upload | Monday 8 March 2027     |
| Essay Upload                    | Monday 8 March 2027     |
| Full Project Submission         | Monday 15 March 2027    |

<!-- SerializedQuery END -->
