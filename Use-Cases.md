

|Use Case Name        	| #1. PatientRecordsProblem	|
|----------------------	|---	|
|Related Artifacts 	|  US 01.01.01, US 01.01.02, US 01.01.03	|
|Participating Actors 	|  Patient 	|
|Goal                 	|  Record a new problem 	|
|Trigger              	|  Patient clicks add a new problem 	|
|Precondition         	|  Patient has logged in successfully 	|
|Postcondition        	|  New problem is created, and problems are displayed 	|
| **Basic Flow**	| **Description** |
| 1 	| User select add new problem  	|
| 2 	| System prompts user to enter Title and Brief Description  	|
| 3		| User enters Title 	|
| 4		| User enters Description 	|
| 5		| User clicks submit to add problem 	|
| 6 	| System adds new problem to list of problems and displays list of problems  	|
| **Exceptions**	| **Description** |
| 3		| User enters Title greater than 30 characters	|
| 3.1 	| System displays error message	|
| 3.2 	| Return to step 3	|
| 4 	| User enters description greater than 300 characters  	|
| 4.1 	| System displays error message  	|
| 4.2 	| Return to step 5  	|

-------------------------


|Use Case Name        	|   #2. PatientViewsProblemList	|
|----------------------	|---	|
|Related Artifacts 		|   US 01.02.01	|
|Participating Actors 	|   Patient |
|Goal                 	|   Patient views list of problems and their titles, dates, and number of records	|
|Trigger              	|   Patient clicks 'Problems' button or is on the home screen	|
|Precondition         	|   Patient is logged in and has problems	|
|Postcondition        	|   The patient's problems are displayed	|
| **Basic Flow** 	| **Description** 	|
| 1 	|   User clicks 'Problems' button	|
| 2 	|   System displays activity with all the problems, their titles, their dates and their number of records|
| **Exceptions**	|  **Description**|
| 2		| System loading problem list fails, displays error message	|
| 2.1		| Returns to log in page	|

-------------------------

|Use Case Name        	| #3. PatientEditsProblem	|
|----------------------	|---	|
|Related Artifacts 		|  US 01.03.01, US 01.01.02, US 01.01.03	|
|Participating Actors 	|  Patient 	|
|Goal                 	|  Editing an existing problem 	|
|Trigger              	|  Patient selects a problem from the list of problems	|
|Precondition         	|  Patient has logged in successfully, and is viewing the list of problems 	|
|Postcondition        	|  The problem is modified 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User select edit from the problem's menu  	|
| 2 	| System presents the user with the existing details (title, date, description)  	|
| 3 	| User clicks the respective field to edit	|
| 4 	| System allows user to edit field 	|
| 5 	| User modifies field 	|
| 6 	| User clicks save 		|
| 7		| System updates the details and displays the problem list  	|
| **Exceptions**	|  **Description**|
| 3		| System loading fails to load record, displays error message and displays problem list	|
| 6		| User enters "Title" greater than 30 characters	|
| 6.1 	| System displays error message	|
| 6.2 	| Return to step 4	|
| 7 	| System fails to update details and display problem list, displays error message   	|
| 7.1 	| Return to step 4  	|

-------------------------

|Use Case Name        	|   #4. PatientDeletesProblem	|
|----------------------	|---	|
|Related Artifacts 		| US 01.04.01  	|
|Participating Actors 	|  Patient 	|
|Goal                 	|  Delete an existing problem 	|
|Trigger              	|  User clicks a problem and selects delete 	|
|Precondition         	|  User has logged in successfully, and is viewing a problem   	|
|Postcondition        	|  Selected problem is deleted	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User clicks problem to be deleted  	|
| 2 	| System displays problem 	|
| 3 	| User clicks delete 	|
| 4 	| System displays pop up asking the user to confirm to delete problem 	|
| 5 	| User clicks yes  	|
| 6 	| System deletes problem, updates problem list and no longer displays that problem  	|
| **Exceptions** 	| **Description** 	|
| 5		| User presses cancel or action is interrupted	|
| 5.1 	| Go to step 1	|
| 6		| System failed to delete problem, displays error message 
| 6.1 |Returns to problem list 	|

-------------------------

|Use Case Name        	| #5. PatientAddsRecordsToProblems	|
|----------------------	|---	|
|Related Artifacts 		| US 01.05.01, US 02.02.01, US 02.08.01	|
|Participating Actors 	|  Patient 	|
|Goal                 	|  Adding records to an existing problem 	|
|Trigger              	|  Patient selects a problem from the list of problems, and clicks on add record	|
|Precondition         	|  Patient has logged in successfully, and has selected a problem  	|
|Postcondition        	|  The record is added to the specific problem 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User clicks the add record option	|
| 2 	| System displays record detail fields 	|
| 3		| User enters optional fields 	|
| 4		| User clicks save 		|
| 5		| System creates a record with a timestamp and displays record list	|
| **Exceptions**	|  **Description**|
| 5		| System fails to save record, display error message 	|
| 5.1		| Return to step 3	|

-------------

|Use Case Name        	| #6. PatientAddsGeoLocationToRecord	|
|----------------------	|---	|
|Related Artifacts 		|  US 01.05.01, US 02.02.01, US 02.03.01, US 10.01.01	|
|Participating Actors 	|  Patient 	|
|Goal                 	|  Adding geolocation to a record 	|
|Trigger              	|  Patient is adding a record and clicks the "Geolocation" icon	|
|Precondition         	|  Patient has logged in successfully, and is viewing edit record details 	|
|Postcondition        	|  The geolocation is associated to a record 	|
|Extends 				|  #5. PatientAddsRecordsToProblems	|
| **Basic Flow** 	| **Description** 	|
| 1		| User clicks the "Geolocation" icon	|
| 2 	| System displays a map	|
| 3		| User identifies and pinpoints a location 	|
| 4		| System drops a pin at specified location 	|
| 5 	| User hits plus icon to save 	|
| 6		| System adds geolocation to the record and displays record information 	|
| **Exceptions**	|  **Description**|
| 4		| System fails to drop a pin, displays error	|
| 4.1		| Return to step 3	|
| 6		| System fails to save location, displays error message.	|
| 6.1		| Return to step 2	|
-------------

|Use Case Name        	| #7. PatientAddsBodyLocationToRecord	|
|----------------------	|---	|
|Related Artifacts 		|  US 01.05.01, US 02.02.01, US 02.04.01, US 11.03.01, US 11.05.01, US 11.06.01, US 11.08.01, US 11.09.01 |
|Participating Actors 	|  Patient 	|
|Goal                 	|  Adding body location to a record 	|
|Trigger              	|  Patient is editing a record and clicks the "Body location" icon	|
|Precondition         	|  Patient has logged in successfully, and is viewing edit record details 	|
|Postcondition        	|  The body location(s) is associated to a record 	|
|Extends 				|  #5. PatientAddsRecordsToProblems	|
| **Basic Flow** 	| **Description** 	|
| 1		| User clicks the "Body location" icon	|
| 2 	| System displays a paper-cut out doll of front and back	|
| 3		| User selects body location from paper-doll cut out	|
| 4		| System displays x on spot user selected 	|
| 5		| System prompts user to enter a label 	|
| 6		| User enters a label 	|
| 7 	| User hits save 	|
| 8		| System adds body location photo to the record and displays record information 	|
| 9		| System saves body location photo to local and to database	|
| **Exceptions**	|  **Description**|
| 3		| User selects previous body location photo 	|
| 3.1		| System displays body location photo 	|
| 3.2		| User selects a point on the photo 	|
| 3.3		| System displays x on the point selected by the user 	|
| 3.4		| User selects save 	|
| 3.5		| System returns to previous menu 	|
| 3		| User selects camera icon to take a new body location photo 	|
| 3.1		| System opens camera 	|
| 3.2		| User takes photo	|
| 3.3		| System displays photo 	|
| 3.4		| User selects point on the photo	|
| 3.5		| System displays x on the point selected by the user  	|
| 3.6		| User selects save 	|
| 3.7		| System returns to previous menu 	|
| 8		| System fails to save body location, displays error 	|
| 8.1		| Return to step 4|
| 9		| System fails to save body location photo to database and local |
| 9.1		| Return to step 8 |

---------------------


|Use Case Name        	| #8. PatientAddsTitleAndCommentToRecord	|
|----------------------	|---	|
|Related Artifacts 		|  US 02.05.01, US 01.05.01, US 02.02.01 |
|Participating Actors 	|  Patient 	|
|Goal                 	|  Adding a title and comment to a record 	|
|Trigger              	|  Patient clicks a record	|
|Precondition         	|  Patient has logged in successfully, and is viewing edit record details 	|
|Postcondition        	|  The title and comment is associated to a record 	|
|Extends 				|  #5. PatientAddsRecordsToProblems	|
| **Basic Flow** 	| **Description** 	|
| 1		| User clicks a record	|
| 2 	| System displays record details	|
| 3		| User adds a title and comment	|
| 4 	| User hits save 	|
| 5		| System adds title and comment to the record and displays record information 	|

-------------------------

|Use Case Name        	|   #9. PatientAddsPhotosToRecord	|
|----------------------	|---	|
|Related Artifacts 		|  US 02.09.01, US02.06.01, US 09.01.01, US 09.01.02, US 09.03.01, US 01.05.01, US 11.01.01, US 11.02.01, US 11.03.01, US 11.04.01|
|Participating Actors 	|  Patient 	|
|Goal                 	|  To take similar pictures to view progression between records	|
|Trigger              	|  User creates a new record and adds a new photo 	|
|Precondition         	|  User has logged in successfully and has selected record to add a photo to	|
|Postcondition        	|  Record contains a photo that has a consistent style with previous photos	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User selects to add a new photo to record 	|
| 2 	| System shows previous record's photos so the user can see style	|
| 3 	| If there are multiple photos for the previous record, the system prompts the user to select a photo that they would like to compare to  	|
| 4 	| System prompts the user if they are ready to take new photo 	|
| 5 	| User selects yes 	|
| 6 	| System opens camera with a transparent view of the selected photo	|
| 7 	| User takes photo  	|
| 8 	| System shows user photo and asks if they would like to save or retake   	|
| 8.1	| User selects save, go to step 8    	|
| 8.2	| User selects retake, return to step 6   	|
| 9 	| System saves the photo to record   	|
| 10	| System displays a front and back body image and prompts the user to select body location for photo  	|
| 11	| User selects body location of the photo from body image     	|
| 12	| System saves the body location user selected for that photo     	|
| 13	| System saves the photo to the record     	|
| 14 	| System displays record details	|
| **Exceptions** 	| **Description** 	|
| 1		| Record contains 10 photos 	|
| 1.1	| System display error message, go to step 14	|
| 2		| There is no image in a previous record 	|
| 2.1 	| System doesn't display any photos and skips to step 5	|
| 8		| Photo is larger than 65536 bytes 	|
| 8.1	| System prompts the user if they want to compress the image file with a warning of losing image quality |
| 8.2	| User selects "Ok" |
| 8.2.1	| System compresses photo 	|
| 8.2.2	| Go to step 10 	|
| 8.3	| User selects "Cancel" 	|
| 8.3.1 | Go to step 2 	|
| 12 | System fails to body location, displays error	|
| 12.1 | Return to step 11 	|
| 13 | System fails to save photo to record, displays error	|
| 13.1 | Return to step 11 	|

-------------------------


|Use Case Name        	|   #10. PatientViewsProblemRecords	|
|----------------------	|---	|
|Related Artifacts 		|   US 02.01.01	|
|Participating Actors 	|   Patient	|
|Goal                 	|   Patient views the records for a problem	|
|Trigger              	|   Patient clicks on a problem	|
|Precondition         	|   Patient is logged in, is viewing the list of problems	|
|Postcondition        	|   All the records and record details for a problem are displayed	|
| **Basic Flow** 	| **Description** 	|
| 1 	|   User clicks on a problem	|
| 2 	|   System displays a list of all the records for that problem, showing details such as the title, description, and photos	|

-------------------------


|Use Case Name        	|   #11. CareProviderViewsProblemRecords	|
|----------------------	|---	|
|Related Artifacts 		|   US 02.01.01	|
|Participating Actors 	|   Care provider	|
|Goal                 	|   Care provider views the records for a patient's problem	|
|Trigger              	|   Care provider clicks on a patient's problem	|
|Precondition         	|   Care provider is logged in and is assigned to the patient, is viewing patient list	|
|Postcondition        	|   All the records and record details for a patient's problem are displayed	|
| **Basic Flow** 	| **Description** 	|
| 1 	|   User clicks on a patient	|
| 2 	|   System shows that patient's problems	|
| 3 	|   User clicks on a problem	|
| 4 	|   System shows all the records for that problem, including relevant details such as title, description and photos	|

-------------------------


|Use Case Name        	| #12. PatientViewsPhotoSlideShow	|
|----------------------	|---	|
|Related Artifacts 		|  US 02.10.01	|
|Participating Actors 	|  Patient 	|
|Goal                 	|  View a slideshow of all pictures from a problem 	|
|Trigger              	|  Patient selects a problem from the list of problems, and clicks on the slideshow icon	|
|Precondition         	|  Patient has logged in successfully and has problem(s) 	|
|Postcondition        	|  All pictures in a problem are displayed in a slideshow format 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User selects a problem from the list of problems  	|
| 2		| User clicks Slideshow from menu	|
| 3 	| System redirects to a new window and displays all the pictures consecutively with a time interval between each one 	|
| 4		| System redirects to problem list	|
-------------------------



|Use Case Name        	| #13. CreatingUserProfile	|
|----------------------	|---	|
|Related Artifacts 		|  US 03.01.01, US 03.01.02, US 03.01.03,US 03.04.01 |
|Participating Actors 	|  Patient, care provider 	|
|Goal                 	|  Creating a user profile 	|
|Trigger              	|  User opens the application and selects creates new profile	|
|Precondition         	|  User has the application opened	|
|Postcondition        	|  User profile is created 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| System prompts "Login" or "Signup" 	|
| 2		| User chooses "Signup" 	|
| 3 	| System asks the user if they are a patient or a care provider  	|
| 4 	| User clicks the respective option	|
| 5| System prompts the user to enter their userid with restrictions as hints, email address and phone number 	|
| 6		| User enters userid, email address and phone number and clicks "OK" 	|
| 7	| System saves userid, email address and phone number, and re-direct to the login page after creating the account successfully	|
| **Exceptions** 	| **Description** 	|
| 6     | User enters userid less than 8 characters	|
| 6.1	| System displays error message	|
| 6.2 	| Return to step 6	|
| 7 	| System fails to create account, displays error	|
| 7.1 	| Return to step 10 	|

-------------------------

|Use Case Name        	|   #14. PatientEditsContactInfo	|
|----------------------	|---	|
|Related Artifacts 		|   US 03.02.01	|
|Participating Actors 	|   Patient	|
|Goal                 	|   Edit contact info in user profile	|
|Trigger              	|   Patient clicks 'Edit' button	|
|Precondition         	|   Patient is viewing their profile	|
|Postcondition        	|   Patient's profile with updated contact info is displayed	|
| **Basic Flow** 	| **Description** 	|
| 1 	|   Patient clicks 'Edit Profile' button 	|
| 2 	|   System prompts for new email and phone number	|
| 3 	|   User enters updated email and phone number	|
| 4 	|   System updates user's contact info and displays their profile with the updated info	|
| **Exceptions** 	| **Description** 	|
| 4     | System fails to update information, displays error 	|
| 4.1	| Return to step 3	|

-------------------------

|Use Case Name        	| #15. ViewUserInformation	|
|----------------------	|---	|
|Related Artifacts 		|  US 03.03.01 	|
|Participating Actors 	|  Patient, Care provider 	|
|Goal                 	|  View contact information of a user 	|
|Trigger              	|  User selects the profile button from the menu	|
|Precondition         	|  User has logged in successfully 	|
|Postcondition        	|  Contact information is displayed 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User selects profile button  	|
| 2 	| System displays the type of user and their contact information 	|


-------------------------


|Use Case Name        	| #16. SearchingDatabaseUsingKeywords	|
|----------------------	|---	|
|Related Artifacts 		|  US 04.01.01	|
|Participating Actors 	|  Patient, care provider 	|
|Goal                 	|  Search problems or records by keywords, body location, geolocation	|
|Trigger              	|  User enters the keyword for searching the item in the database 	|
|Precondition         	|  User has logged in successfully  	|
|Postcondition        	|  Items with specific keyword and filters being displayed 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User clicks on the search icon 	|
| 2 	| System prompts the search bar with a drop-down list of optional filters	|
| 3		| User enters the keyword in the search bar 	|
| 4		| User clicks the "Search icon" 	|
| 5		| System returns the requested items containing the keyword	|
| **Exceptions** 	| **Description** 	|
| 4		| System could not find the keyword in the database	|
| 4.1	| System displays "Items not found" message	|
| 4.2	| Go to step 2	|
| 5	| System fails to search, displays error	|
| 5.1	| return to step 2	|

-------------------------


|Use Case Name        	| #17. SearchingDatabaseUsingGeolocation	|
|----------------------	|---	|
|Related Artifacts 		|  US 04.02.01	|
|Participating Actors 	|  Patient, care provider 	|
|Goal                 	|  Search problems or records by geolocation	|
|Trigger              	|  User enters a location for searching a geolocation 	|
|Precondition         	|  User has logged in successfully  	|
|Postcondition        	|  Items matching geolocation are displayed 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User clicks on the search icon 	|
| 2 	| System prompts the search bar with a drop-down list of optional filters	|
| 3		| User clicks on the drop-down filter option 	|
| 4		| System shows two filtering option, "Geo-location", and "Body-location"  	|
| 5		| User clicks on geo-location	|
| 6		| System prompts the user to enter a location name	|
| 7		| User enters a location name and clicks "OK"	|
| 8		| User clicks the "Search icon" 	|
| 9		| System returns the requested items containing the location filter|
| **Exceptions** 	| **Description** 	|
| 8		| System could not found the keyword in the database	|
| 8.1	| System displays "Items not found" message	|
| 8.2	| Go to step 2	|
| 9	| System fails to search, displays error	|
| 9.1	| return to step 6	|
-------------------------


|Use Case Name        	| #18. SearchingDatabaseUsingBodyLocation	|
|----------------------	|---	|
|Related Artifacts 		|  US 04.03.01	|
|Participating Actors 	|  Patient, care provider 	|
|Goal                 	|  Search problems or records by body location	|
|Trigger              	|  User selects a body location 	|
|Precondition         	|  User has logged in successfully  	|
|Postcondition        	|  Records matching body location are displayed 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User clicks on the search icon 	|
| 2 	| System prompts the search bar with a drop-down list of optional filters	|
| 3		| User clicks on the drop-down filter option 	|
| 4		| System shows two filtering option, "Geo-location", and "Body-location"  	|
| 5		| User clicks on "Body-location"	|
| 6		| System prompts the user to select a body location photo	|
| 7		| User selects a body location photo and clicks "OK"	|
| 8		| User clicks the "Search icon" 	|
| 9		| System returns records containing the body location photo selected |
| **Exceptions** 	| **Description** 	|
| 8		| System could not found the body photo location in the database	|
| 8.1	| System displays "Items not found" message	|
| 8.2	| Go to step 2	|
| 9	| System fails to search, displays error	|
| 9.1	| return to step 6	|

-------------------------

|Use Case Name        	|   #19. CareProviderViewsAssignedPatients	|
|----------------------	|---	|
|Related Artifacts 		|   US 06.01.01	|
|Participating Actors 	|   Care Provider	|
|Goal                 	|   View list of assigned patients	|
|Trigger              	|   Care Provider signs in	|
|Precondition         	|   Care Provider has an account and has added patients	|
|Postcondition        	|   List of assigned patients is displayed	|
| **Basic Flow** 	| **Description** 	|
| 1 	|   User logs in	|
| 2 	|   System displays list of patients assigned to the care provider	|
| **Exceptions** 	| **Description** 	|
| 2		| System fails to display patient list, displays error	|
| 2.1	| Return to step 1	|

-------------------------

|Use Case Name        	|   #20. CareProviderAddsAssignedPatient	|
|----------------------	|---	|
|Related Artifacts 		|   US 07.01.01	|
|Participating Actors 	|   Care Provider	|
|Goal                 	|   Patient is added to a care provider's assigned patients	|
|Trigger              	|   Care Provider clicks 'Add A New Patient'	|
|Precondition         	|   Care Provider is logged in and patient has a profile	|
|Postcondition        	|   Patient is assigned to Care Provider and patient list is displayed	|
| **Basic Flow** 	| **Description** 	|
| 1 	|   User clicks 'Add Patient'	|
| 2 	|   System prompts user to enter a patient's user id	|
| 3 	|   User enters patient's user id	|
| 4 	|   System filters patients and displays users accordingly	|
| 5 	|   User selects patient to add 	|
| 6 	|   System adds user 	|
| **Exceptions** 	| **Description** 	|
| 3		| User enters invalid user id	|
| 3.1 	| System displays error message	|
| 3.2 	| Return to step 2	|
| 3.1 	| User scans patient's QR code	|
| 3.2 	| Go to step 6	|
| 6		| System fails to add patient, displays error message 	|
| 6.1 	| Return to step 2	|

-------------------------


|Use Case Name        	| #21. CareProviderBrowsesProblems	|
|----------------------	|---	|
|Related Artifacts 		|  US 07.01.02	|
|Participating Actors 	|  Care provider 	|
|Goal                 	|  View a patients problem(s) 	|
|Trigger              	|  Care provider selects a patient profile	|
|Precondition         	|  Care provider has logged in successfully, has added the patient and is browsing all assigned patients 	|
|Postcondition        	|  All problems of a patient are displayed	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User selects a patient  	|
| 2		| System displays the history of all problems added for the patient	|
| **Exceptions** 	| **Description** 	|
| 2		| System fails to display problem history, displays error message 	|
| 2.1 	| Return to step 1	|

-------------------------

|Use Case Name        	| #22. CareProviderAddsCommentRecord	|
|----------------------	|---	|
|Related Artifacts 		|  US 07.01.03, US 02.07.01	|
|Participating Actors 	|  Care provider 	|
|Goal                 	|  Add a comment record 	|
|Trigger              	|  Care provider selects a problem from the list of problems, and clicks on add record	|
|Precondition         	|  Care provider has logged in successfully, has added the patient, is on the patient profile |
|Postcondition        	|  The comment record is added to the specific problem 	|
|Extends				|  #18. CareProviderBrowsesProblems 	|
| **Basic Flow** 	| **Description** 	|
| 1		| System displays the history of all problems added for the patient 	|
| 2		| User selects a problem 	|
| 3		| System displays a history of all records added for the problem 	|
| 4 	| User clicks the plus icon to add a comment  	|
| 5		| System displays a comment field	|
| 6		| User enters comment 	|
| 7 	| User clicks save button  	|
| 8		| System saves the comment record under the respective problem with a timestamp and the care providers name and returns to the problem lists	|
| **Exceptions** 	| **Description** 	|
| 8		| System fails to save comment record, displays error message 	|
| 8.1 	| Return to step 6	|

-------------------------

|Use Case Name        	| #23. DataSynchronization	|
|----------------------	|---	|
|Related Artifacts 		|  US 08.01.01	|
|Participating Actors 	|  Patient	|
|Goal                 	|  Saving the data on the device when offline and re-synchronizing the data on the web when online 	|
|Trigger              	|  Patient clicks to save a new or an edited problem 	|
|Precondition         	|  Patient has logged in successfully and is offline 	|
|Postcondition        	|  Data is saved on the device and is ready for synchronization 	|
|Includes				|  #1. PatientRecordsProblem, #5. PatientAddsRecordsToProblems 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User has incorporated some changes  	|
| 2 	| System saves the changes on the device and checks for internet connection 	|
| 3 	| Upon internet connectivity 	|
| 4 	| System starts synchronizing the data  	|
| **Exceptions** 	| **Description** 	|
| 4		| System loses connectivity	|
| 4.1 	| Return to step 2	|


---------------------


|Use Case Name        	| #24. UserViewsRecordPhotos	|
|----------------------	|---	|
|Related Artifacts 		|  US 09.02.01	|
|Participating Actors 	|  Patient, Care provider 	|
|Goal                 	|  View a photograph attached to a record 	|
|Trigger              	|  User selects a problem from the list, then selects the photo icon from a record	|
|Precondition         	|  User has logged in successfully and is viewing the history of problems; Care provider has added the patient 	|
|Postcondition        	|  A selected photograph of a record is displayed 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User selects a problem from the list of problems  	|
| 2 	| System presents the user with the existing records of the problem 	|
| 3 	| User selects the photo icon on the record	|
| 4		| System displays the photos for the record	|
| 5		| User selects a photo 	|
| 6 	| System displays the photo enlarged	|

| **Exceptions** 	| **Description** 	|
| 4		| System fails to display record information, displays error message 	|
| 4.1 	| Return to step 3	|
| 8		| System fails to display photograph, displays error message 	|
| 4.1 	| Return to step 6	|
-------------------------

|Use Case Name        	| #25. ViewGeoLocationOfRecord	|
|----------------------	|---	|
|Related Artifacts 		|  US 10.02.01, US 10.01.01|
|Participating Actors 	|  Care Provider, Patient 	|
|Goal                 	|  View all geolocations of a record on a map 	|
|Trigger              	|  User selects a problem from the list of problems, a record, and clicks on the "Geolocation" icon 	|
|Precondition         	|  User has logged in successfully and is viewing the history of problems 	|
|Postcondition        	|  All geolocations of a record are displayed on the map 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User selects a problem from the history of problems  	|
| 2 	| System presents the user with the existing records of the problem 	|
| 3 	| User selects the geolocation on a particular record |
| 4 	| System displays a map with pinpointed location for that record	|
| **Exceptions** 	| **Description** 	|
| 2		| System fails to display records, displays error message 	|
| 2.1 	| Return to step 1	|
| 4		| System fails to display maps with pinpoints, displays error message 	|
| 4.1 	| Return to step 4	|

-------------------------

|Use Case Name        	| #26. MapShowingProblemRecords	|
|----------------------	|---	|
|Related Artifacts 		|  US 10.03.01, US 10.01.01	|
|Participating Actors 	|  Patient, Care Provider 	|
|Goal                 	|  View a map of all geolocations for patient problems 	|
|Trigger              	|  User clicks Map icon on a problem detail page	|
|Precondition         	|  User has logged in successfully 	|
|Postcondition        	|  Map showing all the records of a specific patient 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User clicks "Map" button on the patient's problem history list  	|
| 2 	| System shows the map with pinpoints from all records	|
| **Exceptions** 	| **Description** 	|
| 2		| System fails to display map with pinpoints, displays error message 	|
| 2.1 	| Return to step 1	|

-------------------------

|Use Case Name        	| #27. CareProviderCallsPatient	|
|----------------------	|---	|
|Related Artifacts 		|  	|
|Participating Actors 	|  Care Provider 	|
|Goal                 	|  Care provider calls patient 	|
|Trigger              	|  User clicks on patient's phone number	|
|Precondition         	|  User has logged in and has added patients	|
|Postcondition        	|  Phone call is initiated to patient 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User clicks on a patient   	|
| 2 	| System displays the patient's contact info and problems |
| 3 	| User clicks on the patient's phone number |
| 4 	| System opens phone application and dials patient's number |
| **Exceptions** 	| **Description** 	|
| 2		| System fails to display patient contact info, displays error message 	|
| 2.1 	| Return to step 1	|
| 4		| System fails to open phone application, displays error message 	|
| 2.1 	| Return to step 2	|
-------------------------


|Use Case Name        	| #28. CareProviderEmailsPatient	|
|----------------------	|---	|
|Related Artifacts 		|  	|
|Participating Actors 	|  Care Provider 	|
|Goal                 	|  Care provider emails patient 	|
|Trigger              	|  User clicks on patient's email	|
|Precondition         	|  User has logged in and has added patients	|
|Postcondition        	|  Email is initiated to patient 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User clicks on a patient   	|
| 2 	| System displays the patient's contact info and problems |
| 3 	| User clicks on patient's email |
| 4 	| System opens email application and creates a new email with subject being the problem name |
| **Exceptions** 	| **Description** 	|
| 2		| System fails to display patient contact info, displays error message 	|
| 2.1 	| Return to step 1	|
| 4		| System fails to open email application, displays error message 	|
| 2.1 	| Return to step 2	|

-------------------------

|Use Case Name            | #29. UserLogsInOnNewDevice    |
|----------------------    |---    |
|Related Artifacts         |  US 03.05.01    |
|Participating Actors     |  Patient, Care provider     |
|Goal                     |  User logs in on a new device     |
|Trigger                  |  User is on log in page    |
|Precondition             |  User exists as a user and is on new device and not logged in   |
|Postcondition            |  User is logged in on a new device       |
|Includes         |   #13. CreatingUserProfile   |
| **Basic Flow**     | **Description**     |
| 1     | System displays log in page       |
| 2     | System prompts user to enter username  |
| 3     | User enters username and clicks "OK"  |
| 4     | System Prompts user to authenticate and opens QR scanner  |
| 5     | User scans QR code from previous device  |
| 6     | System logs user in |
| **Exceptions** 	| **Description** 	|
| 6		| System fails to log user in 	|
| 4.1 	| Return to step 1	|
| 3		| User selects QR scanner 	|
| 4.1 	| Go to step 5	|
-------------------------

|Use Case Name            | #30. PatientSharesShortCodetoProvider    |
|----------------------    |---    |
|Related Artifacts         |  US 03.06.01    |
|Participating Actors     |  Patient, Care provider     |
|Goal                     |  Care provider adds patient by scanning a a QR code |
|Trigger                  |  Patient shows care provider QR code     |
|Precondition             |  Patient and care provider have existing accounts and both are logged in   |
|Postcondition            |  Patient is added by care provider by scanning QR code       |
|Includes         |      |
| **Basic Flow**     | **Description**     |
| 1     | Patient clicks on profile       |
| 2     | System displays profile with QR code  |
| 5     | Care provider clicks add patient |
| 6     | System displays search |
| 7     | Care Provider clicks scan QR code icon |
| 8     | System launches scanner |
| 9     | Care provider points camera at patient's QR code |
| 10     | System reads QR code and adds patient to care provider |
| **Exceptions** 	| **Description** 	|
| 8		| System fails to scan QR code 	|
| 8.1 	| Return to step 8	|

-------------------------

|Use Case Name            | #31. PatientSharesShortCode    |
|----------------------   |---    |
|Related Artifacts        |  US 03.07.01    |
|Participating Actors     |  Patient    |
|Goal                     |  Patient browses on a new device by logging in with QR code |
|Trigger                  |  Patient shows QR code     |
|Precondition             |  Patient has existing accounts is logged in displaying QR code  |
|Postcondition            |  Patient scans code and is now logged in on new device       |
|Includes         |      |
| **Basic Flow**     | **Description**     |
| 1     | Patient using a new device is on main log in screen and selects QR code      |
| 2     | System displays scanner  |
| 3     | Patient points scanner at previous phone showing QR code   |
| 4     | System reads QR code and logs in new device and displays patients problems |
| **Exceptions** 	| **Description** 	|
| 2		| System fails to display QR code 	|
| 2.1 	| Return to step 1	|
| 4		| System fails to scan QR code 	|
| 4.1 	| Return to step 2	|
-------------------------

|Use Case Name            | #32. PatientRemovesBodyLocationPhoto    |
|----------------------   |---    |
|Related Artifacts        |  US 11.07.01  |
|Participating Actors     |  Patient    |
|Goal                     |  Patient removes a body location photo|
|Trigger                  |  Patient selects body location from menu  |
|Precondition             |  Patient is logged in with existing photos  |
|Postcondition            |  Body location photo is removed       |
|Includes         |      |
| **Basic Flow**     | **Description**     |
| 1     | Patient selects body location photos    |
| 2     | System displays photos  |
| 3     | Patient selects a photo  |
| 4     | System displays a photo |
| 5     | Patient selects delete icon from menu|
| 6     | System deletes photo |
| **Exceptions** 	| **Description** 	|
| 2		| System fails to display photos 	|
| 2.1 	| Return to step 1	|
| 6		| System fails to delete a photo 	|
| 6.1 	| Return to step 2	|
-------------------------

|Use Case Name            | #33. ApplicationHosting    |
|----------------------   |---    |
|Related Artifacts        |  US 12.01.01  |
|Participating Actors     |  SysAdmin    |
|Goal                     |  Host application on a server |
|Trigger                  |  Application is started     |
|Precondition             |  Application has server connectivity  |
|Postcondition            |  Application data is hosted in server        |
|Includes         |      |
| **Basic Flow**     | **Description**     |
| 1     | User connects to Elastic Search database    |
| 2     | System sends and retrieves data to database  |
| 3     | User sees data from server in app   |
| **Exceptions** 	| **Description** 	|
| 2		| System fails to send and receive data 	|
| 2.1 	| Return to step 1	|
-------------------------

|Use Case Name        	| #34. MapShowingRecordLocations	|
|----------------------	|---	|
|Related Artifacts 		|  US 10.03.01, US 10.01.01	|
|Participating Actors 	|  Patient, Care Provider 	|
|Goal                 	|  View a map of all geolocations for a patient problem 	|
|Trigger              	|  User clicks Map icon on the record page	|
|Precondition         	|  User has logged in successfully 	|
|Postcondition        	|  Map showing all the records of a specific patient for that problem	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User clicks "Map" button on the patient's record history list  	|
| 2 	| System shows the map with pinpoints from all records for the one problem	|
| **Exceptions** 	| **Description** 	|
| 2		| System fails to display map with pinpoints, displays error message 	|
| 2.1 	| Return to step 1	|

-------------------------

|Use Case Name        	| #35. UserAddsRecordOnAnotherDevice	|
|----------------------	|---	|
|Related Artifacts 		|  US 01.05.01, US 02.02.01, US 02.08.01	|
|Participating Actors 	|  Patient	|
|Goal                 	|  Patient adds a record on another device, new device refreshes to show new record  	|
|Trigger              	|  User refreshes record list on new device 	|
|Precondition         	|  User has logged in successfully on two devices and add a record on one device and is viewing record list  	|
|Postcondition        	|  User pulls down on screen to refresh record list, new record appears 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User pulls down on record list on one device   	|
| 2 	| System refreshes record list on device and shows all up to date records including new record added on another device	|
| **Exceptions** 	| **Description** 	|
| 2		| System fails to refresh, displays error 	|
| 2.1 	| Return to step 1	|

-------------------------

|Use Case Name        	| #36. UserAddsProblemOnAnotherDevice	|
|----------------------	|---	|
|Related Artifacts 		|  US 01.01.01, US 01.01.02, US 01.01.03	|
|Participating Actors 	|  Patient	|
|Goal                 	|  Patient adds a problem on another device, new device refreshes to show new problem  	|
|Trigger              	|  User refreshes problem list on new device 	|
|Precondition         	|  User has logged in successfully on two devices and add a problem on one device and is viewing record list  	|
|Postcondition        	|  User pulls down on screen to refresh problem list, new record appears 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User pulls down on record list on one device   	|
| 2 	| System refreshes problem list on device and shows all up to date problems including new problem added on another device	|
| **Exceptions** 	| **Description** 	|
| 2		| System fails to refresh, displays error 	|
| 2.1 	| Return to step 1	|

-------------------------

|Use Case Name        	| #37. UserAddsCommentOnAnotherDevice	|
|----------------------	|---	|
|Related Artifacts 		|  US 01.01.01, US 01.01.02, US 01.01.03	|
|Participating Actors 	|  Careprovider	|
|Goal                 	|  Careprovider adds a comment on another device, new device refreshes to show new comment  	|
|Trigger              	|  User refreshes comment list on new device 	|
|Precondition         	|  User has logged in successfully on two devices and add a comment on one device and is viewing comment list  	|
|Postcondition        	|  User pulls down on screen to refresh comment list, new comment appears 	|
| **Basic Flow** 	| **Description** 	|
| 1 	| User pulls down on comment list on one device   	|
| 2 	| System refreshes comment list on device and shows all up to date comment including new comment added on another device	|
| **Exceptions** 	| **Description** 	|
| 2		| System fails to refresh, displays error 	|
| 2.1 	| Return to step 1	|

-------------------------