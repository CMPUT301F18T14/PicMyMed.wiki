Structure:

https://docs.google.com/document/d/1XWnJhgsMdqTvhxbTWudJr0mFOeBibcLzUWOMxCYslVE/edit
^^ Link to google doc to know what case to do next. Put your name next to case you're working on so 2 people don't work on the same one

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

|Use Case Name        	|   ##.PatientViewsProblemList	|
|----------------------	|---	|
|Related Artifacts 	|   US 01.02.01	|
|Participating Actors 	|   Patient |
|Goal                 	|   Patient views list of problems and their titles, dates and number of records	|
|Trigger              	|   Patient clicks 'Problems' button	|
|Precondition         	|   Patient is logged in and has problems	|
|Postcondition        	|   The patient's problems are displayed	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	|   User clicks 'Problems' button	|
| 2 	|   System displays activity with all the problems, their titles, their dates and their number of records	|

-------------------------

|Use Case Name        	| ##.PatientEditsProblem	|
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

-------------------------

|Use Case Name        	|   # PatientDeletesRecord	|
|----------------------	|---	|
|Related Artifacts 	| US 01.04.01  	|
|Participating Actors 	|  User 	|
|Goal                 	|  Delete an existing record 	|
|Trigger              	|  User clicks a record and selects delete 	|
|Precondition         	|  User has logged in successfully and has created records  	|
|Postcondition        	|  Selected record is deleted	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User clicks record to be deleted  	|
| 2 	| System displays record  	|
| 3 	| User clicks delete 	|
| 4 	| System displays pop up asking the user to confirm to delete record 	|
| 5 	| User clicks yes  	|
| 6 	| System deletes record, updates record list and no longer displays that record  	|

-------------------------

|Use Case Name        	|   ##.PatientViewsProblemRecords	|
|----------------------	|---	|
|Related Artifacts 	|   US 02.01.01	|
|Participating Actors 	|   Patient	|
|Goal                 	|   Patient views the records for a problem	|
|Trigger              	|   Patient clicks on a problem	|
|Precondition         	|   Patient is logged in, is viewing the list of problems	|
|Postcondition        	|   All the records and record details for a problem are displayed	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	|   User clicks on a problem	|
| 2 	|   System displays an activity with a list of all the records for that problem, also showing details such as the title, description and photos	|

-------------------------

|Use Case Name        	|   ##.CareProviderViewsProblemRecords	|
|----------------------	|---	|
|Related Artifacts 	|   US 02.01.01	|
|Participating Actors 	|   Care provider, Patient	|
|Goal                 	|   Care provider views the records for a patient's problem	|
|Trigger              	|   Care provider clicks on a patient's problem	|
|Precondition         	|   Care provider is logged in and is assigned to the patient, is viewing patient list	|
|Postcondition        	|   All the records and record details for a patient's problem are displayed	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	|   User clicks on a patient	|
| 2 	|   System shows that patient's problems	|
| 3 	|   User clicks on a problem	|
| 4 	|   System shows all the records for that problem, including relevant details such as title, description and photos	|

-------------------------

|Use Case Name        	| ##.PatientAddsRecordsToProblems	|
|----------------------	|---	|
|Related Artifacts 	| US 01.05.01, US 02.02.01, US 02.03.01, US 02.04.01, US 02.05.01, US 02.06.01, US 02.08.01, US 09.01.01, US 09.01.02, US 09.03.01	|
|Participating Actors 	|  Patient 	|
|Goal                 	|  Adding records to an existing problem 	|
|Trigger              	|  Patient selects a problem from the list of problems, and clicks on add record	|
|Precondition         	|  Patient has logged in successfully, and is viewing the list of problems, and add record field 	|
|Postcondition        	|  The record is added to the specific problem 	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User selects a problem from the list of problems  	|
| 2 	| System presents the user with the existing details, and the adding record option  	|
| 3 	| User clicks the add record option	|
| 4 	| System displays fields such as title, comment, picture, body location, geo-location 	|
| 5.1.1	| User chooses the title 	|
| 6.1.1	| System prompts an editing field with restrictions as hint 	|
| 5.1.2	| User enters the title 	|
| 6.1.2	| System stores the tile, and shows the record field         |
| 5.2.1	| User chooses the comment 	|
| 6.2.1	| System prompts an editing field with restrictions as hint 	|
| 5.2.2	| User enters the comment 	|
| 6.1.2	| System stores the comment,and shows the record field      |
| 5.3.1	| User chooses the picture 	|
| 6.3.1 | System opens up the camera 	|
| 5.3.2 | User takes the picture 	|
| 6.3.2 | System prompts if more pictures need to be added 	|
| 5.3.3 | User chooses "Yes" 	|
| 6.3.3 | Return to step 6.3.1 	|
| 5.3.4 | User chooses "No" 	|
| 6.3.4 | System stores the picture, and shows the record field 	|
| 5.4.1	| User chooses the body location	|
| 6.4.1 | System displays body location doodle 	|
| 5.4.2 | User selects from the doodle  	|
| 6.4.2 | System stores the body location, and shows the record field 	|
| 5.5.1	| User chooses the geo-location 	|
| 6.5.1 | System displays geo-location doodle 	|
| 5.5.2 | User selects from the doodle  	|
| 6.5.2 | System stores the geo-location,and shows the record field 	|
| 7 	| User clicks save button  	|
| 8 	| System saves the record under the respective problem with a timestamp and shows the problem lists	|

| 	|  Exceptions	|
|---	|---	|
| 5.1.2	        | User enters Title greater than 30 characters	|
| 5.1.2.1 	| System displays error message	|
| 5.1.2.2 	| Return to step 4	|
| 5.2.2	        | User enters Title greater than 300 characters	|
| 5.2.2.1 	| System displays error message	|
| 5.2.2.2 	| Return to step 4	|
| 5.3.3 	| User take more than 10 photos	|
| 5.3.3.1 	| System displays error message, and does not store the photo	|
| 5.3.3.2 	| Go to step 6.3.4	|
| 6.3.2 	| System checks if the photo is under 65536 bytes	|
| 6.3.2.1 	| If not, system prompts the user if they want to compress the image file with a warning of losing image quality	|
| 6.3.2.2.1 	| User selects "OK"	|
| 6.3.2.2.2 	| System compresses the photo	|
| 6.3.2.2.3 	| Return to step 6.3.2	|
| 6.3.2.3.1 	| User selects "CANCEL"	|
| 6.3.2.3.2 	| Return to step 6.3.1	|

-------------------------

|Use Case Name        	|   ##.CareProviderAddsCommentRecordToProblem	|
|----------------------	|---	|
|Related Artifacts 	|   US 02.07.01	|
|Participating Actors 	|   Care Provider, Patient	|
|Goal                 	|   Comment record is successfully added to a patient's problem	|
|Trigger              	|   Care Provider clicks 'Add Comment' button	|
|Precondition         	|   Care provider is viewing a patient's problem records	|
|Postcondition        	|   The new comment displays with the patient's problem records	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	|   User clicks 'Add Comment'	|
| 2 	|   System prompts for a comment	|
| 3 	|   User enters comment	|
| 4 	|   System adds comment as a record to the patient's problem and displays the patient's problem records	|

-------------------------

|Use Case Name        	|   # PatientTakingConsistentPhotos	|
|----------------------	|---	|
|Related Artifacts 	|   US 02.09.01, US02.06.01, US 09.01.01, US 09.01.02, US 01.05.01, US 11.03.01|
|Participating Actors 	|  Patient 	|
|Goal                 	|  To take similar pictures to view progression between records	|
|Trigger              	|  User creates new record and adds a new photo 	|
|Precondition         	|  User has logged in successfully and has selected record to add a photo too	|
|Postcondition        	|  Record contains a photo that has a consistent style with previous photos	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User selects add a new photo to record  	|
| 2 	| System shows previous record's photos so user can see style  ```is this how were doing it??```	|
| 3 	| If there’s multiple photos for the previous record, system prompts user to select photo that they would like to replicate in new record  	|
| 3 	| System prompts user if they are ready to take new photo 	|
| 4 	| User selects yes 	|
| 5 	| System opens camera with a transparent view of either the only image in the record or, if there’s multiple photos in the previous record then the selected record is displayed to assist user in taking a consistent image	|
| 6 	| User takes photo  	|
| 7 	| System shows user photo and asks if they would like to save or retake   	|
| 7.1	| User selects save, go to step 9    	|
| 7.2	| User selects retake, return to step 5   	|
| 9 	| System saves photo to record   	|
| 10	| System displays a front and back body image and prompts user to select body location for photo  	|
| 11	| User selects body location of photo from body image     	|
| 12	| System saves records the body location user selected for that photo     	|
| 13	| System asks user if they would like to upload a photo     	|
| 14	| User selects yes, return to step 2   	|
| 15	| User selects no, return to record entry  	|

| 	|  Exceptions	|
|---	|---	|
| 2	| There is no image in a previous record 	|
| 2.1 	| System doesn't display any photos and skips to step 5	|

-------------------------

|Use Case Name        	| ##.CreatingUserProfile	|
|----------------------	|---	|
|Related Artifacts 	|  US 03.01.01, US 03.01.02, US 03.01.03	|
|Participating Actors 	|  Patient, care provider 	|
|Goal                 	|  Creating a user profile 	|
|Trigger              	|  User opens the application and creates new profile	|
|Precondition         	|  User has the application installed on the device 	|
|Postcondition        	|  Respective user profile is created 	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User opens the application  	|
| 2 	| System prompts "Login" or "Signup" 	|
| 3	| User chooses the signup 	|
| 4 	| System asks the user if they are a patient or a care provider  	|
| 5 	| User clicks the respective option	|
| 6	| System prompts the user to enter their userid with restrictions as hint 	|
| 7	| User enters the userid and clicks "OK" 	|
| 8	| System saves the userid, and prompts the user to enter their email address 	|
| 9	| User enters the email address and clicks "OK" 	|
| 10	| System saves the email address, and prompts the user to enter their phone number 	|
| 11	| User enters the phone number and clicks "OK" 	|
| 12	| System saves the phone number, and re-direct to the login page after creating the account successfully	|

| 	|  Exceptions	|
|---	|---	|
| 7     | User enters userid greater than 8 characters	|
| 7.1	| System displays error message	|
| 7.2 	| Return to step 6	|

-------------------------

|Use Case Name        	|   ##.PatientEditsContactInfo	|
|----------------------	|---	|
|Related Artifacts 	|   US 03.02.01	|
|Participating Actors 	|   Patient	|
|Goal                 	|   Edit contact info in user profile	|
|Trigger              	|   Patient clicks 'Edit' button	|
|Precondition         	|   Patient is viewing their profile	|
|Postcondition        	|   Patient's profile with updated contact info is displayed	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	|   Patient clicks 'Edit' button beside their contact info	|
| 2 	|   System prompts for new email and phone number	|
| 3 	|   User enters updated email and phone number	|
| 4 	|   System updates user's contact info and displays their profile with the updated info	|

-------------------------

|Use Case Name        	| ##.SearchingDatabaseUsingKeywords	|
|----------------------	|---	|
|Related Artifacts 	|  US 04.01.01, US 04.02.01, US 04.02.02	|
|Participating Actors 	|  Patient, care provider 	|
|Goal                 	|  Search problems or records by keywords and filters 	|
|Trigger              	| User enters the keyword for searching the item in the database 	|
|Precondition         	| Patient has logged in successfully, and is on the search option page  	|
|Postcondition        	|  Items with specific keyword and filters being displayed 	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User clicks on the option 	|
| 2 	| System prompts the search bar with a drop down list of optional filters	|
| 3.0	| User clicks on drop down filter option 	|
| 4.0 	| System shows two filtering option, "Geo-location", and "Body-location"  	|
| 3.1.1	| User clicks on geo-location	|
| 4.1.1	| System prompts the user to enter a location name	|
| 3.1.2	| User enters a location name and clicks "OK"	|
| 4.1.2	| System returns to step 2 	|
| 3.2.1	| User clicks on body-location	|
| 4.2.1	| System prompts the user to enter a location name	|
| 3.2.2	| User enters a location name and clicks "OK"	|
| 4.2.2	| System returns to step 2 	|
| 3.3	| User enters the keyword in the search bar and clicks the "Search icon"	|
| 4.3	| System returns the requested items containing the keyword and the optional filters	|

| 	|  Exceptions	|
|---	|---	|
| 4.3   | System could not found the keyword in the database	|
| 4.3.0	| System displays "Items not found" message	|
| 4.3.1	| User chooses either to continue the search clicking on the search bar ( return to step 3.3) or to go back to the home page	|

-------------------------

|Use Case Name        	|   ##.CareProviderViewsAssignedPatients	|
|----------------------	|---	|
|Related Artifacts 	|   US 06.01.01	|
|Participating Actors 	|   Care Provider, Patients	|
|Goal                 	|   View list of assigned patients	|
|Trigger              	|   Care Provider clicks 'Patients' button	|
|Precondition         	|   Care Provider is logged in	|
|Postcondition        	|   List of assigned patients is displayed	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	|   User clicks 'Patients' button	|
| 2 	|   System displays list of patients assigned to the care provider	|

-------------------------

|Use Case Name        	|   ##.CareProviderAddsAssignedPatient	|
|----------------------	|---	|
|Related Artifacts 	|   US 07.01.01	|
|Participating Actors 	|   Care Provider, Patient '''I don't think Patient is an actor'''	|
|Goal                 	|   Patient is added to a care provider's assigned patients	|
|Trigger              	|   Care Provider clicks 'Add Patient'	|
|Precondition         	|   Care Provider is logged in and is viewing the assigned patient list	|
|Postcondition        	|   The list of assigned patients is displayed	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	|   User clicks 'Add Patient'	|
| 2 	|   System prompts for new patient's user id	|
| 3 	|   User enters patient's user id	|
| 4 	|   System add  patient to user's assigned patients list and displays the list	|

| 	|  Exceptions	|
|---	|---	|
| 3	| User enters invalid user id	|
| 4.1 	| System toasts "Not a patient. Try again."	|
| 4.2 	| Return to step 2	|

-------------------------

|Use Case Name        	| ##.DataSynchronization	|
|----------------------	|---	|
|Related Artifacts 	|  US 08.01.01	|
|Participating Actors 	|  Patient ''' I think this would also be caregiver because they can add comments offline?'''	|
|Goal                 	|  Saving the data on the device when offline and re-synchronizing the data on the web when online 	|
|Trigger              	|  Patient clicks to save a new or an edited problem 	|
|Precondition         	|  Patient has logged in successfully 	|
|Postcondition        	|  Data is saved on the device and is ready for synchronization 	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| Upon editing or adding a problem, user clicks "SAVE"  	|
| 2.0 	| System saves the problem on the device and checks for internet connection 	|
| 2.1 	| Upon internet connectivity, system requests the user if they want to synchronize the data	|
| 3 	| User selects "YES"  	|
| 4 	| System starts synchronizing the data, and toasts "Data is synchronized" upon completion  	|

| 	|  Exceptions	|
|---	|---	|
| 4	| System loses connectivity	|
| 4.1 	| System toasts "No connection: Data is not synchronized!"	|
| 4.2 	| Return to step 2	|

---------------------

|Use Case Name        	| ##.MapShowingProblemRecords	|
|----------------------	|---	|
|Related Artifacts 	|  US 10.03.01	|
|Participating Actors 	|  Patient, Care Provider 	|
|Goal                 	|  View a map of all records for a patient 	|
|Trigger              	|  User clicks "MAP" on a problem detail page	|
|Precondition         	|  User has logged in successfully 	|
|Postcondition        	|  Map showing all the records for a specific problem of a specific patient 	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User clicks "MAP" button on a problem description page  	|
| 2.0 	| System checks if it is connected to internet 	|
| 2.1 	| System shows google map with dots showing each records	|

| 	|  Exceptions	|
|---	|---	|
| 2.0	| System is not connected to internet	|
| 2.1 	| System toasts "No connection: Try later for the Map View of the Record"	|
| 2.2 	| Return to step 1	|

-------------------------

|Use Case Name        	|   ##.TakeBodyLocationPhoto	|
|----------------------	|---	|
|Related Artifacts 	|   US 11.01.01	|
|Participating Actors 	|   Patient	|
|Goal                 	|   Take a photo with a link to a body location	|
|Trigger              	|   Patient clicks 'Add Photo' button	|
|Precondition         	|   Patient is creating or editing a record	|
|Postcondition        	|   The record is displayed with options to continue editing or adding	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	|   User clicks 'Add Photo' button	|
| 2 	|   System displays camera	|
| 3 	|   User takes photo	|
| 4 	|   System displays a body cutout image	|
| 5 	|   User clicks on a location on the image	|
| 6 	|   System asks user if they would like to take a photo of the back	|
| 7	|   User clicks 'Yes'	|
| 8	|   System displays camera	|
| 9	|   User takes photo	|
| 10	|   System displays the a cutout image of the backside of a body	|
| 11	|   User clicks on a location on the image	|
| 12	|   System displays main Add/Edit record activity	|

-------------------------

|Use Case Name        	| ##.PatientViewsProblemSlideShow	|
|----------------------	|---	|
|Related Artifacts 		|  US 02.10.01, US 09.02.01	|
|Participating Actors 	|  Patient 	|
|Goal                 	|  View a slideshow of all pictures from a problem 	|
|Trigger              	|  Patient selects a problem from the list of problems, and clicks on the slideshow icon	|
|Precondition         	|  Patient has logged in successfully 	|
|Postcondition        	|  All pictures in a problem are displayed in a slideshow format 	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User selects a problem from the history of problems  	|
| 2 	| System presents the user with the existing records of the problem 	|
| 3 	| User clicks the 'View all problem pictures" icon	|
| 4		| System collates all pictures in a problem and displays them	|
| 5		| User clicks the "Slideshow" icon	|
| 6 	| System redirects to a new window and displays all the pictures consecutively with a time interval between each one 	|
| 7		| System refers back to step 4	|

-------------------------

|Use Case Name        	| ##.CareProviderBrowsesProblems	|
|----------------------	|---	|
|Related Artifacts 		|  US 07.01.01	|
|Participating Actors 	|  Careprovider 	|
|Goal                 	|  View a patients problem(s) 	|
|Trigger              	|  Caregiver selects a patient profile	|
|Precondition         	|  Careprovider has logged in successfully and has added the patient  	|
|Postcondition        	|  All problems of a patient are displayed	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User conducts an action to browse patient problems  	|
| 2 	| System displays the patient profile of all patients associated with their profile 	|
| 3 	| User selects a patient profile	|
| 4		| System displays the history of all problems added for the patient	|

-------------------------

|Use Case Name        	| ##.CareProviderAddsCommentRecord	|
|----------------------	|---	|
|Related Artifacts 		|  US 07.01.01	|
|Participating Actors 	|  Careprovider 	|
|Goal                 	|  Add a comment record 	|
|Trigger              	|  Careprovider selects a problem from the list of problems, and clicks on add record	|
|Precondition         	|  Careprovider has logged in successfully and has added the patient 	|
|Postcondition        	|  The comment record is added to the specific problem 	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User conducts an action to browse patient problems  	|
| 2 	| System displays the patient profile of all patients associated with their profile 	|
| 3 	| User selects a patient profile	|
| 4		| System displays the history of all problems added for the patient 	|
| 5		| User selects a problem 	|
| 6		| System displays a history of all records added for the problem 	|
| 7 	| User clicks the add record option 	|
| 8 	| System displays an option to enter an optional title|
| 9		| User enters a title 	|
| 10	| System stores the title 	|
| 11	| System displays an option to enter a comment 	|
| 12	| User enters a comment 	|
| 13	| System stores the comment 	|
| 14 	| User clicks save button  	|
| 15	| System saves the record under the respective problem with a timestamp and shows the problem lists	|

| 	|  Exceptions	|
|---		|---	|
| 10        | User enters Title greater than 30 characters	|
| 10.1 		| System displays error message	|
| 10.2	 	| Return to step 8	|
| 13	    | User enters a comment greater than 300 characters	|
| 13.1	 	| System displays error message	|
| 13.2	 	| Return to step 11	|

-------------------------


|Use Case Name        	| ##.PatientViewsRecordPhotos	|
|----------------------	|---	|
|Related Artifacts 		|  US 09.02.01	|
|Participating Actors 	|  Patient, Careprovider 	|
|Goal                 	|  View a photograph attached to a record 	|
|Trigger              	|  User selects a problem from the list of problems, a record, clicks on the "View all record pictures" icon, and selects a partciular photograph	|
|Precondition         	|  User has logged in successfully and is viewing the history of problems; Careprovider has added the patient 	|
|Postcondition        	|  A selected photograph of a record is displayed 	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User selects a problem from the history of problems  	|
| 2 	| System presents the user with the existing records of the problem 	|
| 3 	| User selects a record from the history of records	|
| 4		| System displays information of the record	|
| 5		| User clicks the "View all record photos" icon	|
| 6 	| System displays all photographs attached to the record in a grid	|
| 7		| User selects a photogrpah	|
| 8		| System redirects to a new window and displays the photograph 	|

-------------------------


|Use Case Name        	| ##.AddGeoLocationToRecord	|
|----------------------	|---	|
|Related Artifacts 		|  US 10.01.01	|
|Participating Actors 	|  Patient 	|
|Goal                 	|  Add a geolocation to a map for a record 	|
|Trigger              	|  User selects a problem from the list of problems, a record, and clicks on the "Geolocation" icon 	|
|Precondition         	|  User has logged in successfully and is viewing the history of problems 	|
|Postcondition        	|  The geolocation is added to the record of a problem 	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User selects a problem from the history of problems  	|
| 2 	| System presents the user with the existing records of the problem 	|
| 3 	| User selects a record from the history of records	|
| 4		| System displays information of the record	|
| 5		| User clicks the "Geolocation" icon	|
| 6 	| System displays a map	|
| 7		| User selects identifies and pinpoints a location 	|
| 8		| System drops a pin at specified location 	|
| 9 	| User hits save 	|
| 10	| System adds geolocation to the record and redirects to th diaply of record information 	|

-------------------------

|Use Case Name        	| ##.ViewGeoLocationOfRecord	|
|----------------------	|---	|
|Related Artifacts 		|  US 10.01.01	|
|Participating Actors 	|  Patient 	|
|Goal                 	|  View all geolocations of a record on a map 	|
|Trigger              	|  User selects a problem from the list of problems, a record, and clicks on the "Geolocation" icon 	|
|Precondition         	|  User has logged in successfully and is viewing the history of problems 	|
|Postcondition        	|  All geolocations of a record are displayed on the map 	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User selects a problem from the history of problems  	|
| 2 	| System presents the user with the existing records of the problem 	|
| 3 	| User selects a record from the history of records	|
| 4		| System displays information of the record	|
| 5		| User clicks the "Geolocation" icon	|
| 6 	| System displays a map with all previous pinpointed locations	|


-------------------------

|Use Case Name        	| ##.ViewUserInformation	|
|----------------------	|---	|
|Related Artifacts 		|  US 03.03.01 	|
|Participating Actors 	|  Patient, Careprovider 	|
|Goal                 	|  View contact information of a user 	|
|Trigger              	|  User selects the username of a profile 	|
|Precondition         	|  User has logged in successfully 	|
|Postcondition        	|  A modal with contact information is displayed 	|

| 	|  Basic Flow 	|
|---	|---	|
| 1 	| User selects the username of a profile  	|
| 2 	| System displays the type of user and their contact information 	|