## Entrant
EntrantActivity
| **Responsibilities**                                | **Collaborators**               |
|--------------------------------------------------------|------------------------------------|
|Recognizes user by device | EntrantProfileActivity|
|Displays profile information (including name, email, contact information, profile picture)|EntrantEventActivity|
|Displays Edit_button for a user to edit the profile in EntrantProfileActivity|EventDB|
|Displays the event list from the EventDB|OrganizerActivity|
|Displays a button that allows the user to create a facility profile to get the role of Organizer|Entrant|
|Displays a button that allows the user to create a facility profile to get the role of Organizer|EntrantDB|

EntranProfileActivity
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Displays profile information (including name, email, contact information, profile picture) | EntrantDB|
|Displays a button that allows the user to edit the profile|AdminController|
|Validates any editing|Entrant|
|Generates profile image by name if no image is provided||

EntrantEventActivity
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Displays all the events |EventDB|
|Displays a button that starts the QR code scanner |EventActivity|
|Users can click on an event and join the waiting list, Also check if the waiting list has reached the limit|QRcodeFragment|
|Users can click on an event and exit the waiting list|OrganizerEventActivity|
|Accepts invitation once selected (sign up)|EntrantActivity|
|Declines an Invitation|Entrant|
|Displays a button that shows a list a notifications ||
|Displays a button that allows the user to turn off the notification||

EntrantEventActionFragment
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Displays detail of Event|EventDB|
|Displays button that allows Entrant to join the waiting list|EntrantDB|
|Displays button that allows Entrant to exit the waiting list|Entrant|
|Displays button that allows Entrant to accept the invitation if selected||
|Displays button that allows Entrant to decline the invitation if selected||

EntrantEventController
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Gets the users position when joining waiting list, store it in EntrantDB|EntrantDB|
|Gets and keeps the user profile information in EntrantDB|EventDB|
|Tells EntrantDB to update the event details whether the user declines or accepts the invitation|EntrantEventActionFragment|
|Gets all the events from the EventDB|Entrant|
|Gets and keeps whether user in the waiting list for each Event in EntrantDB|Event|
|Gets and keeps whether user signed up for each Event in EntrantDB||
|Gets and keeps whether user decline the invitation for each Event in EntrantDB||
|Tells EntrantDB to update the event detail whether the user is in the waiting list||
|Tell EventDB to update the waiting list||
|Tell EventDB to update Chosen_list||
|Tell EventDB to update Cancelled_list||
|Tell EventDB to update Final_list||

EntrantDB
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Creates a new Entrant with a name, email, contact information, and profile picture in the Firebase Firestore database|EntrantProfileActivity|
|Updates the changes in the profile of an entrant in the Firebase Firestore database|Entrant|
|Reads the profile information of an entrant in the Firebase Firestore database|EntrantDBController|
|Deletes an entrant in the Firebase Firestore database|EventDB|
|For each event, update if the user joint/exit waiting list|Event|
|For each event, update if the user signed up/declined |AdminController|
|For each event, update if the user is selected||


EntrantDBController
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Connects to the Firebase Firestore database|EntrantDB|

Entrant
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Keeps all the profile information|Event|
|Keeps the record whether user in waiting list of an event|EventDB|
|Keeps the record whether user sign up for an event||
|Keeps the record whether user decline in an event||
|Keeps the record whether user is selected in an event||

## Organizer
OrganizerActivity
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Recognizes user by device|OrganizerProfileActivity|
|Displays facility profile|OrganizerDB|
|Displays the list of event that facility organizes|OrganizerEventActivity|
|Displays Edit_button for user to edit the profile in OrganizerProfileActivity|EntrantDB|
|Displays a button that allow user to create a entrant profile to get a role of entrant|Organizer|

OrganizerProfileActivity
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Displays facility information (including name, email, contact information, profile picture)|OrganizerDB|
|Displays a button that allow user to edit the profile|Organizer|
|Validates any editing||
|Generates profile image by name if no image is provided||

OrganizerEventActivity
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Displays list of Event that organizer create|EventDB|
|Displays a button that allow organizer to create a new Event (lead to OrganizerEventCreateFragment)|Event|
|Allows Organizer to click on an Event and lead user to OrganizerEventActionFragment|EntrantDB|
|Sends notification to chosen entrants|Organizer|
|Send notification to entrants that are not be chosen|LotterySystemFragment|
|Sends notification to Cancelled entrants|EntrantEventActivity|
|Sends notification to all entrants in waiting list|Entrant|
|Sends notification to all entrants in final list|EventDBController|

OrganizerEventCreateFragment
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Allows Organizer to enter details of Event|QRcodeFragment|
|Allows Organizer to set a limit of waiting list|Organizer|
|Allows Organizer to set a number of final enroll|EventDB|
|Verify the information|EventDBController|
|Generate a unique QR code for the event|Event|

OrganizerEventEditFragment
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Displays a button that allows Organizer to edit details of Event|Organizer|
|Displays a button that allows Organizer to edit the limit of waiting list|Event|
|Displays a button that allows Organizer to edit the number of final enrolments|LotterySystemFragment|
|Displays a button that activates the lottery system|EventDB|
|Displays a button that shows a map of the position of entrants on the waiting list|EntrantDB|

OrganizerEventShowListsFragment
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Displays a button that leads Organizer to a screen showing the waiting list|Organizer|
|Displays a button that leads Organizer to a screen showing the chosen list|Event|
|Displays a button that leads Organizer to a screen showing the canceled list|EventDB|
|Displays a button that leads Organizer to a screen showing the final list||

OrganizerEventController
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Gets and keeps the facility profile information in OrganizerDB|OrganizerDB|
|Gets and keeps the list of events that the user creates in OrganizerDB|EventDB|
|Gets the list of event waiting lists from EventDB|EntrantDB|
|Gets the list of event chosen lists from EventDB||
|Gets the list of event canceled lists from EventDB||
|Gets the list of event final lists from EventDB||
|Gets the position of entrants from EntrantDB||
|Tells EventDB to update the waiting list||
|Tells EventDB to update the chosen list||
|Tells EventDB to update the canceled list||
|Tells EventDB to update the final list||

OrganizerDB
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Creates a new facility with all detailed information in the Firebase Firestore database|OrganizerDBController|
|Updates changes in profile in the Firebase Firestore database after editing|OrganizerEventController|
|Reads the profile information of a facility in the Firebase Firestore database|OrganizerProfileActivity|
|Deletes facility in the Firebase Firestore database|AdminController|
|Stores the list of events that the organizer creates||

OrganizerDBController
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Connects to the Firebase Firestore database|OrganizerDB|

Organizer
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Keeps all the facility information|Event|
|Keeps the list of events that Organizer create|EventDB|

## Administrator
AdminActivity
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Recognizes user by device|Event|
|Allows Admin to select a facility profile for viewing and editing|Organizer|
|Allows Admin to select an event for viewing and editing|EntrantProfileActivity|
|Allows Admin to select an entrant profile for viewing and editing|OrganizerProfileActivity|

AdminController
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Gets all information of a facility from OrganizerDB|OrganizerDB|
|Gets all information of an entrant from EntrantDB|EntrantDB|
|Gets all information of an event from EventDB|EventDB|
|Tells OrganizerDB to remove the facility profile|OrganizerProfileActivity|
|Tells OrganizerDB to remove the facility profile image|Event|
|Tells OrganizerDB to remove all events corresponding to the deleted facility|EntrantProfileActivity|
|Tells EntrantDB to remove the entrant profile||
|Tells EntrantDB to remove the entrant profile image||
|Tells EventDB to remove the entrant from the waiting list in Events||
|Tells EventDB to remove the entrant from the chosen list in Events||
|Tells EventDB to remove the entrant from the canceled list in Events||
|Tells EventDB to remove the entrant from the final list in Events||
|Tells EventDB to remove an Event||

## Event
EventActivity
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Displays an event’s information obtained from EventController|OrganizerEventActivity|
|Displays current waiting list status|Entrant|
|Displays current chosen list status|EventDB|
|Displays current final list status|QRcodeFragment|
|Allows organizers and administrators to check the canceled list|LotterySystemFragment|
|Allows entrants to sign up for the event|EntrantDB|
|Moves entrant from the chosen list to the canceled list if they reject the invitation|Organizer|
|Moves entrant from the waiting list to the chosen list|EntrantEventActivity|
|Moves entrant from the chosen list to the final list|Event|
|Provides access to QRcodeFragment for joining the waiting list||
|Provides access to QRcodeFragment for checking the details of the event||
|Allows organizer to activate LotterySystemFragment if the event is oversubscribed||
|Allows organizer to activate LotterySystemFragment if an entrant rejects the invitation||

QRcodeFragment
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Displays a unique QR code for the entrant|EntrantEventActivity|
|Provides validation of the QR code for the entrant|Event|
|Provides regeneration of the QR code if entrants refresh the QR code|EventDB|
|Provides a scanning function for the QR code for the event|Entrant|
|Allows organizer to check the QR code|OrganizerEventCreateFragment|

LotterySystemFragment
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
| Displays the lottery system for oversubscribed events|Entrant|
| Provides notification for entrants from the waiting list|Event|
| Provides selection for entrants from the waiting list|OrganizerEventActivity|

EventDB
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Stores a new event in the Firebase Firestore database, including details about waiting list, chosen list, canceled list, final list, hashed QR code, and organizer|OrganizerEventShowListsFragment|
|Updates an event in the Firebase Firestore database, including details about waiting list, chosen list, canceled list, final list, hashed QR code, and organizer|Event|
|Deletes an event in the Firebase Firestore database, including details about waiting list, chosen list, canceled list, final list, hashed QR code, and organizer|Organizer|
||QRcodeFragment|

EventController
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Gets any change in the waiting list|LotterySystemFragment|
|Gets any change in the chosen list|EventDB|
|Gets any change in the canceled list|Event|
|Gets any change in the final list|EventActivity|
|Provides EventActivity a waiting list of all the entrants, queried from EventDB||
|Provides EventActivity a chosen list of all the entrants, queried from EventDB||
|Provides EventActivity a canceled list of all the entrants, queried from EventDB||
|Provides EventActivity a final list of all the entrants, queried from EventDB||
|Provides EventActivity a lottery system of all the selections of entrants, queried from EventDB||
|Tells EventDB to update details of the event, including changes in waiting list, chosen list, canceled list, and final list||                 

EventDBController
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Connects to the Firebase Firestore database|EventDB|

Event
| **Responsibilities**                                         | **Collaborators**            |
|--------------------------------------------------------------|------------------------------|
|Keeps an event list for all the events|Organizer|
|Keeps a waiting list for entrants that need to wait to participate in the event|Entrant|
|Keeps a chosen list for entrants that are chosen from the lottery system|LotterySystemFragment|
|Keeps a canceled list for canceled entrants|QRcodeFragment|
|Keeps a final list of the entrants that will participate in the event|EntrantDB|
|Keeps QR code for the event|Event|
|Keeps entrant’s information and status|Entrant|

