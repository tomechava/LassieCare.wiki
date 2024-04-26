# UPDATED REQUIREMENT LIST:

FR01: If a user logs in, then they shall have access to app features and functionalities.
* TS01: User table (Done)
* TS02: Registration & Login form (Done)
* TS03: Authentication & Authorization (Done)

FR02: The system shall enable users to view, add, update, and delete pet profiles including information such as pet's name, breed, age, and medical history. 
* TS01: Pet database (In progress): Campo raza y revisar campos 
* TS02: View pet: DB query, front end view
* TS03: Edit pet: DB query, front end view, information update form
* TS04: Add pet: DB query, front end view, information upload form

FR03: The system shall provide a feature for users to upload and store pet health documents in a secure, digital format. 

FR04: The system shall offer daily pet care Reminder to walk out the pet.
* TS01: DB table: fk_id_pet, date, time, count
* TS02: view, query, form
* TS03: Reminders: CRON jobs

FR05: The system shall enable users to receive notifications for pet care reminders via email. (Depends on FR04)

FR06: The system shall allow users to access veterinary advice within the platform, categorized by common pet health issues. (AI prompt) 
* TS01: API integration (Done)
* TS02: Create Prompt (In progress)
* TS03: DB data integration with prompt

FR07:The system must notify the user if the pet's information has not been updated in the past 30 days.

FR08: The system shall ensure all user data is encrypted and stored securely to protect privacy and confidentiality. (Password, etc...) 

FR09: The system shall support data export functionality, allowing users to download their pet’s documents and health reports.  

FR10: The system shall include a feedback mechanism for users to submit suggestions or report issues with the software. 
* TS01: Create feedback DB table
* TS02: Send feedback form

FR11: The system shall be accessible from various web browsers and devices, ensuring responsive design for mobile users. 


***
# MODIFICATIONS
***
FR01: If a user logs in, then they shall have access to their pet's profile and management features.

Change: 

FR01: If a user logs in, then they shall have access to app features and functionalities.

* TS01: User table
* TS02: Registration & Login form
* TS03: Authentication & Authorization
*** 
FR02: The system shall enable users to add, update, and delete pet profiles including information such as pet's name, breed, age, and medical history.

Change: 

FR02: The system shall enable users to view, add, update, and delete pet profiles including information such as pet's name, breed, age, and medical history. 

* TS01: Pet database
* TS02: View pet: DB query, front end view
* TS02: Edit pet: DB query, front end view, information update form
* TS02: Add pet: DB query, front end view, information upload form
*** 
FR03: The system shall provide a feature for users to upload and store pet health documents in a secure, digital format.

Change: 

None
*** 
FR04: The system shall allow users to share selected pet documents with third parties, such as veterinarians, via a secure link.

Change: 

DELETED
*** 
FR05: The system shall implement an AI algorithm to analyze pet information and provide health advice specific to the pet’s breed and medical history.

Change: 

DELETED
*** 
FR06: The system shall offer daily, personalized pet care reminders (e.g., feeding, medication, exercise) based on the pet's profile.

Change:
 
FR06: The system shall offer daily pet care Reminder to walk out the pet.
* TS01: DB table: fk_id_pet, date, time, count
* TS02: view, query, form
* TS03: Reminders: CRON jobs

*** 
While a pet's health status is marked as critical, the system shall prompt the user to seek immediate veterinary assistance.

Change: 

TO BE DETERMINED
*** 
FR07: The system shall allow users to customize the timing and frequency of pet care reminders.

Change: 

DELETED
*** 
FR08: The system shall provide a scheduling feature for vet appointments, integrating with popular calendar applications.

Change: 

DELETED
*** 
The system should recommend scheduling regular check-ups with a veterinarian based on the pet's age and medical history.

Change: 

TO BE DETERMINED
*** 
FR09: The system shall enable users to receive notifications for upcoming vet appointments and pet care tasks via email.

Change: 

FR09: The system shall enable users to receive notifications for pet care reminders via email. (Depends on FR06)
*** 
FR10: The system shall offer a feature for tracking the pet's exercise activities, including walks, through manual entry.

Change: 

DELETED
*** 
FR11: The system shall generate reports summarizing the pet’s health trends over time, based on the data entered by the user.

Change: 

TO BE DETERMINED
*** 
FR12: The system shall allow users to access veterinary advice within the platform, categorized by common pet health issues.

Change: 

FR12: The system shall allow users to access veterinary advice within the platform, categorized by common pet health issues. (AI prompt) 
* TS01: API integration (Done)
* TS02: Create Prompt (In progress)
* TS03: DB data integration with prompt
*** 
The system must accurately track and display the last time each pet's information was updated for user verification.

Change: 

The system must notify the user if the pet's information has not been updated in the past 30 days.
*** 
FR13: The system shall ensure all user data is encrypted and stored securely to protect privacy and confidentiality.

Change: 

NONE
*** 
FR14: The system shall provide a search functionality for users to find specific documents or information within their pet profiles.

Change: 

DELETED
*** 
FR15: The system shall support data export functionality, allowing users to download their pet’s documents and health reports. 

Change: 

NONE
*** 
FR16: The system shall include a feedback mechanism for users to submit suggestions or report issues with the software.

Change: 

FR16: The system shall include a feedback mechanism for users to submit suggestions or report issues with the software. 
* TS01: Create feedback DB table
* TS02: Send feedback form
*** 
FR17: The system shall maintain a log of all user activities within the platform for auditing and security purposes.

Change: 

DELETED
*** 
FR18: The system shall be accessible from various web browsers and devices, ensuring responsive design for mobile users.

Change: 

NONE
*** 
FR19: The system shall integrate with external veterinary databases for up-to-date health advice, where applicable.

Change: 

DELETED
*** 
FR20: The system shall comply with all relevant legal and regulatory requirements regarding data protection and veterinary advice.

Change: 

DELETED
*** 