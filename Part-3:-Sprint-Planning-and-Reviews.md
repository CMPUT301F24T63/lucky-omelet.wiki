# Sprint 1: October 20-24
## User stories are planned
* LongFei: Create basic Java Class (Event.java, User.java, Facility.java, Control,java, etc.); understand the logic of the backend and implement user operations in User class. 
* Peilun: ([US 02.01.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/17)),([US 02.02.03](https://github.com/CMPUT301F24T63/lucky-omelet/issues/44)),
Create interfaces (CreateEventActivity.java, QRCodeDialogFragment.java,ViewEventActivity.java).
* Reuben ([US 02.02.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/20)),([US 02.06.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/28)),([US 02.06.02](https://github.com/CMPUT301F24T63/lucky-omelet/issues/29)),([US 02.06.03](https://github.com/CMPUT301F24T63/lucky-omelet/issues/30)) Create Activities (ChosenListManageActivity.java, WaitingListManageActivity.jave, CancelledListManageActivity.java, FinalListManageActivity.java)
* Steven: XML
* Weibo: XML
* Zhen ([US 02.01.03](https://github.com/CMPUT301F24T63/lucky-omelet/issues/19))

## Sprint Review
### Attendance:
- [x] LongFei
- [x] Peilun
- [x] Reuben 
- [x] Steven
- [x] Weibo
- [x] Zhen

### Work completed:
* LongFei: Work Completed. 
* Peilun: Interfaces for creating event, showing QR code, and viewing event created load mock data before database is interactable.
* Steven: Finished more than half of the layouts.
* Zhen: Implement the function of the facility
* Reuben: Activities for chosen list, waiting list, cancelled list and final list were completed and was waiting on database to be interactable to test complete functionality.
* Weibo: write and fix some XML
* Most part of the XML
### Work not completed
* Some part of the implementation of the User story depends on later part implementation and database
### What could be improved?
* LongFei: Need test files to verity the correctness of user operations. 
* Peilun: Input validation steps (no empty strings except for WaitingList size), adjustments for UI (moving Upload Image button to Creating/Editing Event to free space on View Event). 
* Steven: proper constraints should be added.
* Reuben: Navigation between Waiting, Selected, Cancelled and Final Lists using the bottom Navigation Bar.
* Weibo: XML layout and constraint
* Zhen: The different cases if an user enter the facility page for their different roles
# Sprint 2: October 25-31
## User stories are planned
* LongFei: Write backend tests to debug and verify backend logic; start integration of Firestore database; create mock up data for frontend testing. 
* Peilun: ([US 02.01.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/17)),([US 02.02.03](https://github.com/CMPUT301F24T63/lucky-omelet/issues/44)), ([US 02.03.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/22)), ([US 02.02.03] (https://github.com/CMPUT301F24T63/lucky-omelet/issues/44))
Created interfaces (AllEventActivity.java, MapDialogFragment.java, ManageEventMembersDialogFragment.java)
Extended existing interfaces by adding geolocation toggle, input validation to disallow empty string inputs besides WaitingList size, Added arguments to QRCodeDialog to only display hashcode text and Publish Event button from CreateEventActivity (and not ViewEventActivity).
Responded to feedback by shifting AllEvent list to separate activity/screen to reduce clutter, shifting Upload Image Button to Creating/Editing Event, Join button is only displayed for non-enrolled Entrants)
* Reuben ([US 02.02.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/20)),([US 02.06.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/28)),([US 02.06.02](https://github.com/CMPUT301F24T63/lucky-omelet/issues/29)),([US 02.06.03](https://github.com/CMPUT301F24T63/lucky-omelet/issues/30)) Fix Bottom Navigation bar and Add unit tests to ensure that Waiting List, Chosen List, Cancelled List and Final List are populated and displayed correctly.
* Steven: XML
* Weibo: XML
* Zhen (User Story: [US 02.01.03](https://github.com/CMPUT301F24T63/lucky-omelet/issues/19))


## Sprint Review
### Attendance:
- [x] LongFei
- [x] Peilun
- [x] Reuben
- [x] Steven
- [x] Weibo
- [x] Zhen

### Work completed: 
* Longfei: Backend tests are done; Backend logic is verified. Can correctly write control data to database (except notifications). Mock up data are created. 
* Peilun: Interfaces for AllEvents, Map, ManageEventMembers created. Interface is extended (geolocation toggle, input validation, variable display of UI elements). Responded to feedback.
* Steven: All the layouts are done.
* Weibo: create dialogs for each activity, fix some XML
* Profile action
* Static Control and mock data
* Event,facility,user profile and member lists
* Implementation of the User story in week 1 and week 2
### Work not completed
* Code documentation
* Test cases
### What could be improved?
* Longfei: Design new database structure for notifications, and continue working on reading data from database. 
* Peilun: Integration to be able to read/write event data from database. Add intent tests for existing requirements.
* Steven: Add proper constraints.
* Weibo: respong to feedback on layout and font, unify the style 
* Fixed bottom navigation bar to navigate between the 4 Lists and added unit tests for to ensure the lists are populated correctly.
   
# Sprint 3: November 1-8
## User stories are planned
* LongFei: Continue working on the database and help with frontend integration of user operations. 
* Peilun ([US 02.01.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/17)),([US 02.02.03](https://github.com/CMPUT301F24T63/lucky-omelet/issues/44)), ([US 02.03.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/22)), ([US 02.02.03] (https://github.com/CMPUT301F24T63/lucky-omelet/issues/44))
Added ability to read/write event data from database, Added intent tests for functionality.
* Reuben ([US 02.05.03](https://github.com/CMPUT301F24T63/lucky-omelet/issues/27)), ([US 02.06.04](https://github.com/CMPUT301F24T63/lucky-omelet/issues/31)) Add functionality in Chosen List to draw replacement applicants from the waiting list using the ReRoll button. Implement functionality to allow organizers to cancel entrants from the chosen list that did not sign up for the event. 
* Steven  ([US 01.04.03 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/10)),([US 01.04.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/8)),([US 01.04.02](https://github.com/CMPUT301F24T63/lucky-omelet/issues/9)),([US 01.02.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/3)),([US 01.02.02](https://github.com/CMPUT301F24T63/lucky-omelet/issues/4)),([US 02.05.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/25)),([US 02.07.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/32)),([US 02.07.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/33)),([US 02.07.03](https://github.com/CMPUT301F24T63/lucky-omelet/issues/34))
* Weibo: XML
* Zhen: UML diagram. 


## Sprint Review
### Attendance:
- [x] LongFei
- [x] Peilun
- [x] Reuben
- [x] Steven 
- [x] Weibo
- [x] Zhen

### Work completed:
* Longfei: After debugging with Steven, database writing and reading are fully functional. Help with frontend development. 
* Peilun: Added ability to read/write Event activity with help from Longfei. Added intent tests for completed functionality.
* Steven: Implement create/edit/view user/facility profile, notification list, notify button, notification setting button, event list screen, and also fixed the problems in Event creation.
* Reuben: Ensured the Reroll button worked properly to draw replacements from chosen list and added functionality to cancel entrants that did not sign up for the event from the Chosen List  and move them to the cancelled list by long-pressing on the entrant. Also tested the code with the Database after it was completely initialized.
* Weibo: understand code; respond to feedback: unify the style and font on each screen; empty string check in dialog; notification button function; correctly define back function in landing page
### Work not completed
* Add notification setting field in User class
* Add waiting list limit
### What could be improved?
* Longfei: Notification database structure should allow multiple notifications for one user:event pair.  
* Peilun: Transferring previous functionality to new design (input validation, UI decluttering)
* Steven: Check empty string, maybe add some test
* Reuben: Add some tests.
* Zhen: UML diagram
* Weibo: more user input part should be test with unexpected input; write test; the remove button of notification cannot delete data from firestore; manage member list are wrongly stacked causing slow running and unexpected transition animation; maybe add a revert action in notification if mistakenly click button; dialog cannot accept too long input


# Sprint 4: November 11-21
## User stories are planned
* LongFei:
* Peilun：
* Reuben：
* Steven：([US 02.01.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/18)),([US 01.06.01 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/14)), ([US 01.06.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/15)), ([US 01.03.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/6)), ([US 01.03.03 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/7)),([US 02.02.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/21)), ([US 03.03.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/38)), ([US 01.08.01 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/43))
* Weibo: 
* Zhen: 


## Sprint Review
### Attendance:
- [x] LongFei
- [x] Peilun
- [x] Reuben
- [x] Steven 
- [x] Weibo
- [x] Zhen

### Work completed:
* Longfei: 
* Peilun: 
* Steven: generate pictures by name, generate qr code, scan qr code and view event detail, warn if event requires geo-location, read geo location from the user, store geolocations, view locations in the map.
* Reuben: 
* Weibo: 
### Work not completed
* Data in the local machine needs to be updated if there is a change in the database.
* 
### What could be improved?
* Longfei: 
* Peilun: 
* Steven: handle the case where qr is invalid, resize image.
* Reuben: 
* Zhen: 
* Weibo: 

# Sprint 5: November 22-29
## User stories are planned
* LongFei:
* Peilun：
* Reuben：
* Steven：Improve and debug all previous feature
* Weibo: 
* Zhen: 


## Sprint Review
### Attendance:
- [x] LongFei
- [x] Peilun
- [x] Reuben
- [x] Steven 
- [x] Weibo
- [x] Zhen

### Work completed:
* Longfei: 
* Peilun: 
* Steven: Javadoc, logo. Help rebuild the data structure. Debugging for most of the time.
* Reuben: 
* Weibo: 