# Sprint 4: November 11-21
## User stories are planned
* Longfei: Changed basic java classes(backend structure) and database so that data can update without requiring reopen the app. 
* Peilun：([US 03.01.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/35)), ([US 03.02.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/36)), ([US 03.07.01](https://github.com/orgs/CMPUT301F24T63/projects/1/views/1?pane=issue&itemId=82969279&issue=CMPUT301F24T63%7Clucky-omelet%7C42)). Added Admin deletion functionality for events, facilities, and profiles through delete ImageButtons and long-press on list entries. 
* Reuben：([US 03.04.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/39)), ([US 03.06.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/40)) Implemented features for admin to view facilities on long-press of facilities icon in the landing page and to view users by long-pressing profile icon on landing page 
* Steven：([US 02.01.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/18)),([US 01.06.01 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/14)), ([US 01.06.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/15)), ([US 01.03.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/6)), ([US 01.03.03 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/7)),([US 02.02.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/21)), ([US 03.03.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/38)), ([US 01.08.01 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/43))
* Weibo: image uploading for event, profile; store image in firebase; unify and adjust the constraint of UI
* Zhen: update the storyboard of entrant, UML diagram


## Sprint Review
### Attendance:
- [x] Longfei
- [x] Peilun
- [x] Reuben
- [x] Steven 
- [x] Weibo
- [x] Zhen

### Work completed:
* Longfei: Simplify the backend structure (delete hard references) so that code is cleaner and data can update real time. 
* Peilun: Remove events, facilities, profiles in two ways (longpress on list items, "Trash Can Delete Icon") on respective view pages.
* Steven: generate pictures by name, generate qr code, scan qr code and view event detail, warn if event requires geo-location, read geo location from the user, store geolocations, view locations in the map.
* Reuben: Long-press to view facilities list and users list for admin.
* Weibo: image uploading for event, profile; store image in firebase; unify and adjust the constraint of UI
* Zhen: update the storyboard of entrant

### Work not completed
* Some activities are not fully real time updating. 

### What could be improved?
* Longfei: take advantage of the real time update feature and use it in all available java classes. 
* Peilun: Warning prompts for second-order effects of delete actions.
* Steven: handle the case where qr is invalid, resize image.
* Reuben: displaying the lists in better format (Alphabetical order, search within list)
* Zhen: Storyboard update
* Weibo: event list title can be set with different color and expandable, make it easier to distinguish and read

# Sprint 5: November 22-29
## User stories are planned
* Longfei: Fix some animation and real time update issues with some activities. Add delete functions for multiple activities. 
* Peilun：Updating logic, storage, and layout to support time periods for events (registration periods, event periods).
* Reuben：Updated facilities and users list for admin to now include searching within the list and list is sorted in alphabetical order. Fixed real-time updating of Waiting List, Selected List, Cancelled List, Final List on reroll and deleting from the lists to update in real-time with the firestore database. Added javadoc comments for codebase.
* Steven：Improve and debug all previous feature
* Weibo: android Test, event list expandable
* Zhen: UML diagram, Update the colour of UI, delete the search bar in unnecessary XML


## Sprint Review
### Attendance:
- [x] Longfei
- [x] Peilun
- [x] Reuben
- [x] Steven 
- [x] Weibo
- [x] Zhen

### Work completed:
* Longfei: Fixed real time update for most java classes and delete functions for profile, facility and notifications. Added android system notification feature with Steven. 
* Peilun: Added registration period and event period fields to CreateEventDialog, EditEventDialog. Added input validation to enforce date logic (ie registrationStart before registrationEnd before eventStart before eventEnd). Addressed feedback to make CreateEventDialog and EditEventDailog text and windows to be more readable. Updated Organizer Storyboard and Use Case Flows and UI Mockup to match final UI with screenshots. 
* Steven: Javadoc, logo. Help rebuild the data structure. Debugging for most of the time.
* Reuben: Fixed real-time updates for the 4 lists and added javdoc comments for entire codebase.
* Weibo: android Test, event list expandable
* Zhen: UML diagram, Update the colour of UI to solve the issue of Layout improvement of colour, delete the search bar in unnecessary XML, update the storyboard of admin
