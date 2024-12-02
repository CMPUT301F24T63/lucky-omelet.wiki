# Sprint 4: November 11-21
## User stories are planned
* Longfei: Changed backend structure and database so that data can update without requiring reopen the app. 
* Peilun：([US 03.01.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/35)), ([US 03.02.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/36)), ([US 03.07.01](https://github.com/orgs/CMPUT301F24T63/projects/1/views/1?pane=issue&itemId=82969279&issue=CMPUT301F24T63%7Clucky-omelet%7C42)). Added Admin deletion functionality for events, facilities, and profiles through delete ImageButtons and long-press on list entries. 
* Reuben：([US 03.04.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/39)), ([US 03.06.01](https://github.com/CMPUT301F24T63/lucky-omelet/issues/40)) Implemented features for admin to view facilities on long-press of facilities icon in the landing page and to view users by long-pressing profile icon on landing page 
* Steven：([US 02.01.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/18)),([US 01.06.01 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/14)), ([US 01.06.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/15)), ([US 01.03.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/6)), ([US 01.03.03 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/7)),([US 02.02.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/21)), ([US 03.03.02 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/38)), ([US 01.08.01 ](https://github.com/CMPUT301F24T63/lucky-omelet/issues/43))
* Weibo: 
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
* Longfei: 
* Peilun: Remove events, facilities, profiles in two ways (longpress on list items, "Trash Can Delete Icon") on respective view pages.
* Steven: generate pictures by name, generate qr code, scan qr code and view event detail, warn if event requires geo-location, read geo location from the user, store geolocations, view locations in the map.
* Reuben: 
* Weibo: 
* Zhen: update the storyboard of entrant

### Work not completed
* Data in the local machine needs to be updated if there is a change in the database.
* 
### What could be improved?
* Longfei: 
* Peilun: Warning prompts for second-order effects of delete actions.
* Steven: handle the case where qr is invalid, resize image.
* Reuben: 
* Zhen: Storyboard update
* Weibo: 

# Sprint 5: November 22-29
## User stories are planned
* Longfei:
* Peilun：Updating logic, storage, and layout to support time periods for events (registration periods, event periods).
* Reuben：
* Steven：Improve and debug all previous feature
* Weibo: 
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
* Longfei: 
* Peilun: Added registration period and event period fields to CreateEventDialog, EditEventDialog. Added input validation to enforce date logic (ie registrationStart before registrationEnd before eventStart before eventEnd). Addressed feedback to make CreateEventDialog and EditEventDailog text and windows to be more readable. Updated Organizer Storyboard and Use Case Flows and UI Mockup to match final UI with screenshots. 
* Steven: Javadoc, logo. Help rebuild the data structure. Debugging for most of the time.
* Reuben: 
* Weibo: 
* Zhen: UML diagram, Update the colour of UI to solve the issue of Layout improvement of colour, delete the search bar in unnecessary XML, update the storyboard of admin
