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
