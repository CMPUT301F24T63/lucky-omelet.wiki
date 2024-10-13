## Entrant
EntrantActivity
| **Responsibilities**                                | **Collaborators**               |
|--------------------------------------------------------|------------------------------------|
|Recognizes user by device | EntrantProfileActivity|
|Displays profile information (including name, email, contact information, profile picture)|EntrantEventActivity|
|Displays Edit_button for user to edit the profile in EntrantProfileActivity|EventDB|
|Show event details by QR code<br>join the waiting list (record position)|Waiting_list
|Exit the waiting list<br>Get notification when win/lose <br>Turn off notification|Selected_entrants_list
| Accept/decline an invitation (sign up)|Cancelled_entrants_list
|Join the waiting list  by scanning the QR code|Final_sign_up_list
|identified by my device<br> ||








Organizer
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Store user information<br> | Entrant<br>|

Administrator
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Store user information<br> | Entrant<br>|

## List
Waiting_list
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Store user information<br> | Entrant<br>|

Selected_entrants_list
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Store user information<br> | Entrant<br>|

Cancelled_entrants_list
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Store user information<br> | Entrant<br>|

Final_sign_up_list
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Store user information<br> | Entrant<br>|

## Event_relate
Event
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Store user information<br> | Entrant<br>|

QR_code
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Store user information<br> | Entrant<br>|

Lottery_system
| **Responsibilities**                                | **Collaborators**               |
|-----------------------------------------------------|---------------------------------|
|Store user information<br> | Entrant<br>|
