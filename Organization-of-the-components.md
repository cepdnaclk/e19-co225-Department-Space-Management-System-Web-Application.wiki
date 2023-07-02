***
## User
<a name="organization"></a>

### What/Who?
The web app will be used mainly by students, batch representatives, coordinators in charge, etc., to check availability and reserve common spaces on behalf of lecturers or for group projects. A user can sign in using their existing google workspace mail. Anyone with a valid engineering mail address can sign in to view and access the space management system. 

### Attributes
//Attributes of the User, the data that should be known and collected about the user
* Workspace Email
* Name
* Batch

### Behaviors 
* Login/Logout
* Check for the availability of each space at a given moment
* Check the history of reservations made by other users
* If a space is available, add a reservation
* If not available, then add to the waiting list
* Select a responsible person for the reservation
* Edit a reservation
* Cancel a reservation
* Notified if a reservation was cancelled, if the user is in that waiting list. 
***

## Responsible Person

### Who?
A responsible person can be a lecturer or an instructor. They will be added to the system by the administrator. A respnsible person can login to the system using their existing workspace email address. A responsible person is “responsible” for a reservation made by a user. They have the authority to cancel a reservation that they are responsible for. Furthermore, a responsible person themself can reserve an available space. If they are in the waiting list the responsible person will be notified. 

A responsible person can be thought of a subclass (a superset) of a user. 

### Attributes
* Name
* Workspace Mail
* Type
* Date of Creation

### Behaviors
* Login/Logout
* View all the reservations that they are responsible for
* Edit all the reservations that they are responsible for
* Cancel any reservations that they are responsible for
* Notified if a reservation is cancelled, if they were in the waiting list
* Check availability, and reserve a space if available
* Check the reservation history of a given space
*** 

## Administrator

### Who?
The administrator is responsible for both managing users and content within the space management system. The admin can add or remove responsible persons, spaces, manually edit reservations, block spam users.. etc. 

### Attributes
* Name
* Email Address (Dedicated mail addresses using a mail server)
* Date of Creation

### Behaviors


