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
|Gets and keeps the list of event that user browsed in EntrantDB|EntrantEventActionFragment|
|Gets all the events from the EventDB|Entrant|
|Gets and keeps whether user in the waiting list for each Event in EntrantDB|Event|
|Gets and keeps whether user signed up for each Event in EntrantDB||
|Gets and keeps whether user decline the invitation for each Event in EntrantDB||
|Tells EntrantDB to update the event detail whether the user is in the waiting list||
|Tells EntrantDB to update the event details whether the user declines or accepts the invitation||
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

| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|||
|||

