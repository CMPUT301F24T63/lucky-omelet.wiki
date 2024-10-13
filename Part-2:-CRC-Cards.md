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
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||


