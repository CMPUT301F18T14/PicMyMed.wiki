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