# Deliverable 4: PMV + Documentation

## 1. Project requirements


<table class="tg">
<thead>
  <tr>
    <th class="tg-c3ow">Requirement<br>identifier</th>
    <th class="tg-0pky">Requirement</th>
    <th class="tg-0pky">Developed</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky"><span style="font-weight:bold">FR01</span></td>
    <td class="tg-0pky">If a user logs in, then they shall have access to app features and functionalities.</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS01</td>
    <td class="tg-0pky">User table</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS02</td>
    <td class="tg-0pky">Registration &amp; Login form</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS03</td>
    <td class="tg-0pky">Authentication &amp; Authorization</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:bold">FR02</span></td>
    <td class="tg-0pky">The system shall enable users to view, add, update, and delete<br> pet profiles including information such as pet's name, breed, age, and medical history.</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS01</td>
    <td class="tg-0pky">Pet database</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS02</td>
    <td class="tg-0pky">View pet: DB query, front end view</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS03</td>
    <td class="tg-0pky">Edit pet: DB query, front end view, information update form</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS04</td>
    <td class="tg-0pky">Add pet: DB query, front end view, information upload form</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:bold">FR03</span></td>
    <td class="tg-0pky">The system shall provide a feature for users to upload and store pet health documents in a secure,<br> digital format.</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:bold">FR04</span></td>
    <td class="tg-0pky">The system shall offer daily pet care Reminder to walk out the pet.</td>
    <td class="tg-0pky">No</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS01</td>
    <td class="tg-0pky">DB table</td>
    <td class="tg-0pky">Si</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS02</td>
    <td class="tg-0pky">View, query, form</td>
    <td class="tg-0pky">Si</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS03</td>
    <td class="tg-0pky">Reminders: CRON jobs</td>
    <td class="tg-0pky">No</td>
  </tr>
  <tr>
    <td class="tg-0pky">FR05</td>
    <td class="tg-0pky">The system shall enable users to receive notifications for pet care reminders via email.</td>
    <td class="tg-0pky">No</td>
  </tr>
  <tr>
    <td class="tg-0pky">FR06</td>
    <td class="tg-0pky">The system shall allow users to access veterinary advice within the platform, categorized by common pet health issues. (AI prompt)</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS01</td>
    <td class="tg-0pky">API integration</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS02</td>
    <td class="tg-0pky">Create Prompt</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS03</td>
    <td class="tg-0pky">DB data integration with prompt</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">FR07</td>
    <td class="tg-0pky">The system must notify the user if the pet's information has not been updated in the past 30 days.</td>
    <td class="tg-0pky">No</td>
  </tr>
  <tr>
    <td class="tg-0pky">FR08</td>
    <td class="tg-0pky">The system shall ensure all user data is encrypted and stored securely to protect privacy and confidentiality.</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">FR09</td>
    <td class="tg-0pky">The system shall support data export functionality, allowing users to download their pet’s documents and health reports.</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">FR10</td>
    <td class="tg-0pky">The system shall include a feedback mechanism for users to submit suggestions or report issues with the software.</td>
    <td class="tg-0pky">No</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS01</td>
    <td class="tg-0pky">Create feedback DB table</td>
    <td class="tg-0pky">No</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS02</td>
    <td class="tg-0pky">Send feedback form</td>
    <td class="tg-0pky">No</td>
  </tr>
  <tr>
    <td class="tg-0pky">FR11</td>
    <td class="tg-0pky">The system shall be accessible from various web browsers and devices, ensuring responsive design for mobile users.</td>
    <td class="tg-0pky">Yes</td>
  </tr>
</tbody>
</table>

## 2. Infographic

![LASSIECARE PRODUCT INFOGRAPHIC](https://github.com/tomechava/LassieCare/assets/123388920/2939c535-5b71-4036-a7c5-889ae95adcdd)

## 3. System design

### 3.1. Deployment View

![WhatsApp Image 2024-05-21 at 2 33 47 PM](https://github.com/tomechava/LassieCare/assets/94269654/56052bb6-39f9-41ba-b52e-0f28625e45f3)

### 3.2. Implementation View

![Diagrama de componentes (2)](https://github.com/tomechava/LassieCare/assets/94269654/9483b85e-728e-4e99-b8de-471b615e6989)


### 3.3. Data Model

[DATA MODEL](https://dbdiagram.io/d/Lassie-care-v1-65f9fb2aae072629ce70dc09)

## 4. Usability analysis

<table class="tg">
<thead>
  <tr>
    <th class="tg-c3ow">Requirement<br>identifier</th>
    <th class="tg-0pky">Requirement</th>
    <th class="tg-0pky">Developed</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky">FR05</td>
    <td class="tg-0pky">The system shall enable users to receive notifications for pet care reminders via email.</td>
    <td class="tg-0pky">No</td>
  </tr>
  <tr>
    <td class="tg-0pky">FR06</td>
    <td class="tg-0pky">The system shall allow users to access veterinary advice within the platform, categorized by common pet health issues. (AI prompt)</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS01</td>
    <td class="tg-0pky">API integration</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS02</td>
    <td class="tg-0pky">Create Prompt</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS03</td>
    <td class="tg-0pky">DB data integration with prompt</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">FR07</td>
    <td class="tg-0pky">The system must notify the user if the pet's information has not been updated in the past 30 days.</td>
    <td class="tg-0pky">No</td>
  </tr>
  <tr>
    <td class="tg-0pky">FR08</td>
    <td class="tg-0pky">The system shall ensure all user data is encrypted and stored securely to protect privacy and confidentiality.</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">FR09</td>
    <td class="tg-0pky">The system shall support data export functionality, allowing users to download their pet’s documents and health reports.</td>
    <td class="tg-0pky">Yes</td>
  </tr>
  <tr>
    <td class="tg-0pky">FR10</td>
    <td class="tg-0pky">The system shall include a feedback mechanism for users to submit suggestions or report issues with the software.</td>
    <td class="tg-0pky">No</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS01</td>
    <td class="tg-0pky">Create feedback DB table</td>
    <td class="tg-0pky">No</td>
  </tr>
  <tr>
    <td class="tg-0pky">TS02</td>
    <td class="tg-0pky">Send feedback form</td>
    <td class="tg-0pky">No</td>
  </tr>
</tbody>
</table>

## 5. Future work

In a future scene the platform could entirely analyze the medical history of a pet and provide proper feedback in a more accurate manner by knowing more information.

The platform could also provide notifications or reminders for the pet owner to recall the daily needs of the mascot.

The platform could display a graph with different statistics and/or the past information about the care given and pet information.

The platform could have an emergency button to contact your nearest veterinary assistance provider.

## 6. Repository

[LASSIE CARE GITHUB](https://github.com/tomechava/LassieCare)

## 7. Video

Add the link to the video, ensuring access (YouTube, Vimeo).

All members must appear at some point in the video.

Length of the video: Between 00:04:00 and 00:05:00 minutes.

Video structure:

1. Pitch, presented by ONE of the members [00:01:00 minutes].

· Team members

· Project name

· Problem

· Solution

2. Evidence of the application's operation, highlighting the most important functionalities [00:03:00 minutes].

3. Evidence of the Product Owner's and/or potential users' perceptions [00:01:00 minutes].

## 8. Project Management

### 8.1. Backlog

[Backlog](https://github.com/users/tomechava/projects/2)

### 8.2. Weekly Meetings

[Weekly Meetings #4](https://github.com/tomechava/LassieCare/wiki/Weekly-Meetings-Delivery-%234)

### 8.3. Retrospective

[Record Sprint Restrospective after the Sprint Review. Answer the questions: What should we continue to do (best practices)? What should we start doing (process improvements)? What should we stop doing (process problems and bottlenecks)?].

## 9. Sprint Review

1. Pitch from a single team member.

2. Demo of functionality by member, they must be the most representative of the problem. Deployed application.

Present the requirements developed for this Sprint, remembering that they must be those of greatest value to the final product.

