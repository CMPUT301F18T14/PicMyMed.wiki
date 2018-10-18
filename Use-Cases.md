Structure:

|Use Case Name        	|   #	|
|----------------------	|---	|
|Related Artifacts 	|   	|
|Participating Actors 	|   	|
|Goal                 	|   	|
|Trigger              	|   	|
|Precondition         	|   	|
|Postcondition        	|   	|


| 	|  Basic Flow 	|
|---	|---	|
| 1 	|   	|
| 2 	|   	|
| 3 	|   	|
| 4 	|   	|
| 5 	|   	|
| 6 	|   	|

-------------------------

|Use Case Name        	| #1.PatientRecordsProblem	|
|----------------------	|---	|
|Related Artifacts 	|  US 01.01.01, US 01.01.02, US 01.01.03	|
|Participating Actors 	|  Patient 	|
|Goal                 	|  Record a new problem 	|
|Trigger              	|  Patient clicks add a new problem 	|
|Precondition         	|  Patient has logged in successfully 	|
|Postcondition        	|  New problem is recorded 	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User select add new problem  	|
| 2 	| System prompts user to enter Title, Date Started and Brief Description  	|
| 3 	| User enters Title, Date Started and Description and clicks submit	|
| 4 	| System adds new problem to list of problems and displays list of problems  	|

| 	|  Exceptions	|
|---	|---	|
| 3	| User enters Title greater than 30 characters	|
| 3.1 	| System displays error message	|
| 3.2 	| Return to step 2	|
| 3 	| User enters description greater than 300 characters  	|
| 3.1 	| System displays error message  	|
| 3.2 	| Return to step 2  	|

```example how to add comment```
-------------------------
-------------------------

|Use Case Name        	| #2.PatientEditsProblem	|
|----------------------	|---	|
|Related Artifacts 	|  US 01.03.01	|
|Participating Actors 	|  Patient 	|
|Goal                 	|  Editing an existing problem 	|
|Trigger              	|  Patient selects a problem from the list of problems	|
|Precondition         	|  Patient has logged in successfully, and is viewing the list of problems 	|
|Postcondition        	|  The problem is edited 	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User select a problem from the list of problems  	|
| 2 	| System presents the user with the existing details (title, date, description, picture, location)  	|
| 3 	| User clicks the respective field to edit	|
| 4 	| System prompts an editing field with restrictions as hint 	|
| 5 	| User edits and presses enter to save it 	|
| 6 	| System updates the details and displays the list  	|

| 	|  Exceptions	|
|---	|---	|
| 5	| User enters Title greater than 30 characters	|
| 5.1 	| System displays error message	|
| 5.2 	| Return to step 3	|
| 5 	| User enters description greater than 300 characters  	|
| 5.1 	| System displays error message  	|
| 5.2 	| Return to step 3  	|