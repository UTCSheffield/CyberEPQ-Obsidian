### Get On With It

### What does your plan say you are doing?
<!--
* Do that & update your plan/GANTT to record progress\.
* Can’t do that: Change your plan/GANTT (record what the new plan is, why you changed it and how you know it was successful in the next Review form so you don't forget)

-->

```mermaid
flowchart

	task(What does your plan say you are doing?)
	can{Can you do that?}
	task-->can	
	can -- Yes --> do
	can -- No --> change
	do(Do that & update your plan/GANTT to record progress)
	change(Change your plan/GANTT)
	record(Record what the new plan is, why you changed it and how you know it was successful in the next Review form so you don't forget)
	change-->record
	record-->task
	do-->task	
```


---

###  Can you answer your question yet?
  * What info do you not have?
    * Find it and add it to where you are recording your info sources
    * Remember to record some places you looked that you can’t use and why\.