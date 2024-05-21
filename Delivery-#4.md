# Deliverable 4: PMV + Documentation

## 1. Project requirements

[List all functional requirements from Deliverable 1 and indicate which were developed and which were not. If new requirements were defined in the project's development, add them to this table as well. The requirements must be written in the correct format.]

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
</tbody>
</tbody>
</table>

## 2. Infographic

![LASSIECARE PRODUCT INFOGRAPHIC](https://github.com/tomechava/LassieCare/assets/123388920/2939c535-5b71-4036-a7c5-889ae95adcdd)

## 3. System design

### 3.1. Deployment View

[Make a Deployment Diagram illustrating how the different elements of the system (physical product, software, hardware, networks) are integrated to provide the required functionality. The diagram should show the selected architecture. Include the technologies to be used, including names and, if applicable, versions of those technologies. This diagram must be made in a CASE tool and respect the rules of the graphical notation of UML.]

### 3.2. Implementation View

[Make a Component Diagram representing the software modules and their dependency relationships. The diagram must represent all functional requirements. This diagram must be made in a CASE tool and respect the rules of the graphical notation of UML.]

### 3.3. Data Model

[Present the Data Model of your product. A data model shows the logical structure of the data, including the relationships between them, how they are stored and how they are accessed. All this corresponds to the management of information in a permanent way (persistence). It is suggested to make a standardized relational model.].

## 4. Usability analysis

[Perform a usability analysis of the solution. Capture information of users interacting with the solution and fill in the following table.]

Comment / Observation Possible improvement action Improvement implementation (Yes / No)

## 5. Future work

[Indicate what additional functionalities could be included in the future in the proposed solution.]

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

