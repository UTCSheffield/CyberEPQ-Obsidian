# Work Experience do I need to DBS this member of Staff

```mermaid
flowchart TD
	A{"Student under 16?"}
	A -->|No| Z["Output:\nNo children's barred-list route\nfor this supervision"]
	A -->|Yes| B{"Family/personal relationship\nwith no payment?"}

	B -->|Yes| Y["Output:\nUsually excluded from\nregulated activity"]
	B -->|No| C{"Will employee\nteach/train/instruct/\ncare/supervise?"}

	C -->|No| N["Output:\nUsually no DBS\nNever allow barred person"]
	C -->|Yes| D{"Frequent,\n>3 days in 30,\nor overnight?"}

	D -->|No| N
	D -->|Yes| E["Output:\nCan request Enhanced DBS\n+ children's barred list"]
	E --> F["Output:\nNever allow barred person"]


```