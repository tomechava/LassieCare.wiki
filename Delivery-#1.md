# Deliverable #1: Project definition and Software Requirements Specification 
### [High-Level Design](https://www.canva.com/design/DAF8xx8ihx4/qf2kTMGUDw0ed5z56Rsbwg/edit)

### [Weeklys Delivery 1](https://github.com/tomechava/LassieCare/wiki/Weekly-Meetings-Delivery-%231)

***
## Introduction 

### Purpose 

purpose of this software is to provide a service for pet owners to efficiently manage their pet’s needs, documentation, and healthcare through a web-based platform called Lassie's Care. It aims to save time and energy by offering features and AI assistance to streamline pet management tasks. 

### Scope 

a) First, regarding the app´s software, we want to develop Lassie Care through a web-supported environment. As we advance, the consideration of a mobile adaptation may be convenient in terms of comfortability and accessibility.   

  Products Lassie will offer:  

  1) Documentation storage: Following the world´s digitalization trend, we consider is optimal and responsible to offer a data base in which owners of pets can store their pet´s documentation and visualize it and/or share it at any given moment. This will be useful in moments of emergency or just to keep track of your pet on a regular basis.  

  2) Veterinarian advice: Through the implementation of artificial intelligence, considering that it already has access to pets' information, Lassie will be able to analyze and suggest with high accuracy what you should be doing to keep your pet at their most healthy potential. Disclaimer: Veterinarian advice from Lassie will only be available for pure bred pets.   

  3) Rutinary check-ups: For the users that enjoy alarms and reminders, Lassie will offer daily notifications for you to be on point with your pet´s needs. This section includes scheduling for your walks, servings and schedule for food and water and circumstantially medication timings. This will help Lassie create more user flow.  

  

b) Providing features for managing pet information, documentation, and healthcare needs.  

c) Lassie Care is envisioned as a holistic pet care platform that not only simplifies pet management through digital solutions but also enhances the quality of care through innovative features like AI driven advice and routine reminders. Its ultimate goal is to foster a community of well-informed and proactive pet owners ensuring pets receive the best possible care.   

  Benefits: Enhanced pet care management, accessibility and convenience, personalized health insights, improved routine care.  

  Goals: Create a user-friendly digital environment that supports efficient pet care. Leverage in technology such as AI to provide actionable health insights, thereby reducing risks of health issues. Encourage responsible pet ownership through easy access to important documentation and reminders. Expand the app´s range by developing a future mobile version, ensuring that pet care support is always within reach for every user.   

  

d) In alignment with system requirements specifications, Lassie ensures that its development adheres to the principles of user accessibility, data security and scalability. The app´s design is based on web technologies for broad access, with the latent consideration for a mobile adaptation to meet future user´s needs. Data security measures are paramount, particularly for sensitive documentation and health information stored on our platform. Additionally, the app´s architecture is planned to support a possible exponential scalability, allowing the incorporation of features, such as expanded AI capabilities and maybe support for mixed bred pets, based on our own data base feedback and tech advancements.   

 

### 1.3. Product Overview    

1.3.1. Product perspective 

a) System interfaces: Lassie Care is designed primarily to operate individually through web-based tech and focuses on improving pet care through digitalization. However, it has the potential to integrate into larger environments pet care services, veterinary systems and pet related databases. Also, Lassie's Care interacts with external systems, primarily through APIs for the IA functions. 

b) User interfaces: The user interface of Lassie's Care is designed to prioritize user-friendliness and accessibility. It aims to provide a seamless experience for pet owners, regardless of their technical proficiency. The fonts and buttons utilized are carefully chosen to ensure fast loading times and ease of interaction on the web page. 

 

c) Hardware interfaces: To ensure optimal performance and accessibility, several hardware and connectivity requirements must be met for utilizing the platform effectively. First and foremost, a Hard Drive (HD) with a minimum storage capacity of 20 GB is necessary to accommodate application data and user files. Additionally, a stable network internet connection is indispensable for all parties involved in accessing the platform's online features, facilitating seamless communication and interaction. Furthermore, a minimum of 200MB of RAM is essential to guarantee smooth performance and responsiveness, enabling users to navigate the platform effortlessly. These specifications collectively contribute to a robust and efficient user experience, ensuring that individuals can engage with the platform's offerings with ease and reliability. 

 

d) Software interfaces: Lassie's Care boasts compatibility with both Windows and Linux(POR VERSE) operating systems, offering users flexibility across diverse platforms. Python serves as the cornerstone programming language for crafting the platform's backend logic and functionality, while the Django framework provides a sturdy and scalable framework for constructing the web application. To efficiently store and retrieve pet-related data, SQLight is employed as the database management system.  

 

e) Communications interface: Users communicate with the website securely through an HTTPS connection, ensuring data privacy and protection during transmission. 

1.3.2. Product functions 

Lassie's Care offers a range of features to meet the diverse needs of pet owners, including: 

 

a) Comprehensive Pet Profiles: Users can create detailed profiles for their pets, storing vital information such as medical history, dietary preferences, and behavioral traits. 

 

b) Document Management: The platform enables users to upload, store, and organize pet-related documents, such as medical records and vaccination certificates, ensuring easy access whenever needed. 

 

c) AI-Powered Recommendations: Leveraging artificial intelligence, Lassie's Care provides personalized recommendations for pet care, including dietary advice, exercise routines, and healthcare recommendations. 

 

d) Vaccination Reminders: Users receive timely reminders for upcoming vaccinations and appointments, helping them stay proactive in their pet's healthcare regimen. 

 

e) Intuitive User Interface: The UI is designed to be intuitive and user-friendly, with clear navigation paths and easy-to-use interface elements, catering to users of all technical backgrounds. 

 

f) Search Functionality: Users can quickly find specific information using the platform's robust search functionality, saving time and frustration. 

 

1.3.3. User characteristics 

The intended users of Lassie's Care encompass a diverse range of pet owners, including individuals of varying educational levels, experience, and technical expertise. Characteristics influencing usability may include familiarity with technology, comfort level with web-based applications, and the ability to navigate digital interfaces. The platform is designed to accommodate users with disabilities, ensuring accessibility for all. 

1.3.4. Limitations 

Our commitment to safeguarding user data extends to implementing stringent data protection and privacy laws, safeguarding against unauthorized access or misuse. Additionally, terms of service and end-user license agreements are established to ensure transparency and obtain user consent for data usage. Hardware requirements are minimal, necessitating only a device with internet access. To maintain the integrity and security of the application and its data, customers are required to register and log in, ensuring comprehensive coverage and confidentiality. Quality standards encompass reliability, security, availability, scalability, maintainability, and performance, underscoring our dedication to delivering a robust and dependable platform. 

### 1.4. Definitions  

HD: Hard Drive 

RAM: Random Access Memory 

API: Application Programming Interface 

IA: Artificial Intelligence Web-based Technology: Refers to applications or services that are accessed via a web browser over the internet, allowing users to interact with data and perform tasks without the need for installation or local storage. 

API (Application Programming Interface): A set of rules and protocols that allows different software applications to communicate with each other. In the context of Lassie's Care, APIs facilitate interaction with external systems for functionalities such as AI functions. 

Python: A high-level programming language known for its simplicity and readability, commonly used for web development, data analysis, and artificial intelligence applications. 

Django Framework: A popular web development framework for building web applications using the Python programming language. Django provides a set of tools and features to simplify the development process and ensure scalability and security. 

SQLight: A lightweight relational database management system (RDBMS) designed for embedded systems and small-scale applications. SQLight is used in Lassie's Care for efficient storage and retrieval of pet-related data. 

HTTPS (Hypertext Transfer Protocol Secure): An extension of the Hypertext Transfer Protocol (HTTP) used for secure communication over a computer network. HTTPS encrypts data transmitted between the user's web browser and the website, ensuring privacy and security. 

## 2. References 

### a) 
Input Requirements: 

  * Numeric and date type inputs: 

    * Users can manually input numeric data such as integers and decimals for collecting pet information including weight, age, height, and birth date. 

* File inputs: 

  * Users can upload documents for storage and management within the software, including: 

    * Medical records 

    * Birth certifications 

    * Contracts 

    * Reports 

* AI chatbot prompts: 

  * The software will receive prompts for the AI chatbot, which will analyze them along with the pet profile information. 

Output Requirements: 

* File outputs: 

  * Contracts: Generated for services requested and provided. 

  * Document outputs: Reports summarizing the pet’s data over time. 

* AI chatbot outputs: 

  * Text recommendations based on the received prompt and the analysis of pet profile information. 

 

### b) Background information: 

  Lassie’s Care is a website for pet documentation management, accessible veterinary services, AI veterinary recommendations and pet data & habit tracker. The website shall comply with the legal regulations and requirements for digital contract generation between veterinary service providers and pet owner customers. As well as the legal requirements for user terms and agreements for website usage and information management. 

 

 

 

### c) 
* Document Management: 

  * Lassie’s Care provides a centralized platform for pet owners to store and manage important documents related to their pets, such as medical records, birth certifications, contracts, and reports. 

  * This eliminates the need for physical storage and reduces the risk of losing important documents. 

  * Users can easily access and update their pet's documents anytime, anywhere, as long as they have internet access. 

* Accessible Veterinary Services: 

  * The app connects pet owners with veterinary services in their area, making it easier for them to access timely care for their pets. 

  * Users can search for nearby veterinary clinics, and schedule appointments. 

  * This improves accessibility to veterinary care, particularly for pet owners who may face mobility issues or live in remote areas with limited access to veterinary services. 

* Instant Recommendations for Better Pet Well-being: 

  * Lassie’s Care utilizes AI technology to provide instant recommendations for improving pet well-being. 

  * By analyzing the pet's profile information, including weight, age, medical history, and habits, the app can offer personalized recommendations for diet, exercise, preventive care, and behavior training. 

  * These recommendations are based on up-to-date veterinary guidelines and best practices, helping pet owners make informed decisions about their pet's health and wellness. 

  * The instant nature of these recommendations allows pet owners to address any concerns or issues promptly, leading to better overall pet well-being and quality of life. 

 

### d) Security Measures: 

  * The software code and media should be packaged following industry-standard security protocols to ensure the protection of sensitive information, such as pet medical records and user data. 

  * This may involve encryption of data during transmission and storage, implementation of access controls and authentication mechanisms, and regular security audits to identify and mitigate potential vulnerabilities. 

Export Regulations: 

  * If the app is intended for global use, it should comply with export regulations governing the transfer of software and technology across international borders. 

  * This may involve restrictions on the export of certain cryptographic algorithms or technologies, compliance with export control lists, and obtaining necessary licenses or authorizations for exporting the software to specific countries or regions. 

Initial Loading Instructions: 

  * Clear instructions should be provided for users on how to install and set up the software for initial use. 

  * This may include step-by-step installation guides, system requirements, and compatibility checks to ensure a smooth and seamless installation process for users. 

## 3. Specific requirements 

 

### 3.1. External interfaces 

 

Input/Output interfaces: 

3.1.1)  

a. Name of item: User Pet Information input. 

b. Description of purpose: To collect and store pet health documentation and details for analysis. 

c. Source of input or destination of output: User input through web forms, this will be stored in the database. 

d. Valid range, accuracy and/or tolerance: Must include pet´s name, breed, age, medical history; validation for format and completeness. 

e. Units of measure: Textual information, dates (YYYY-MM-DD), numerical values for weight (kg). 

f. Timing Real time input with immediate validation feedback.  

g. Relationships to other inputs/outputs: Directly relates to AI veterinarian advice output.  

h. Data formats: JSON for API interactions, MySQL Lite for database storage.  

 

3.1.2) 

a. AI veterinarian advice output. 

b. To provide health advice and recommendations based on pet´s stored information.  

c. Generated by AI algorithms (most likely ChatGPT by OpenAI), displayed to the users through the web interface.  

d. Advice will be based on current veterinary standards, accuracy depends on the quality of the data of each pet. 

e. N/A. (Textual advice). 

f. Generated on demand when a user queries for advice.  

g. Derives from User pet information input. 

h. Textual advice is displayed through HTML/CSS on web pages. 

 

3.1.3) 

a. Routine management notification output. 

b. To remind pet owners of routine pet care tasks. 

c. Server-side application logic; notifications sent to user´s email or mobile device. 

d. Scheduled times for notifications based on user preferences. 

e. Time (hours, minutes, seconds). 

f. May use data from User Pet Information Input for personalization.  

g. Email text format and push notifications. 

 

### 3.2. Functions 

* FR01: If a user logs in, then they shall have access to their pet's profile and management features. 

* FR02: The system shall enable users to add, update, and delete pet profiles including information such as pet's name, breed, age, and medical history. 

* FR03: The system shall provide a feature for users to upload and store pet health documents in a secure, digital format. 

* FR04: The system shall allow users to share selected pet documents with third parties, such as veterinarians, via a secure link. 

* FR05: The system shall implement an AI algorithm to analyze pet information and provide health advice specific to the pet’s breed and medical history. 

* FR06: The system shall offer daily, personalized pet care reminders (e.g., feeding, medication, exercise) based on the pet's profile. 

* While a pet's health status is marked as critical, the system shall prompt the user to seek immediate veterinary assistance. 

* FR07: The system shall allow users to customize the timing and frequency of pet care reminders. 

* FR08: The system shall provide a scheduling feature for vet appointments, integrating with popular calendar applications. 

* The system should recommend scheduling regular check-ups with a veterinarian based on the pet's age and medical history. 

* FR09: The system shall enable users to receive notifications for upcoming vet appointments and pet care tasks via email or mobile push notifications. 

* FR10: The system shall offer a feature for tracking the pet's exercise activities, including walks, through manual entry. 

* FR11: The system shall generate reports summarizing the pet’s health trends over time, based on the data entered by the user. 

* FR12: The system shall allow users to access veterinary advice within the platform, categorized by common pet health issues. 

* The system must accurately track and display the last time each pet's information was updated for user verification. 

* FR13: The system shall ensure all user and pet data is encrypted and stored securely to protect privacy and confidentiality. 

* FR14: The system shall provide a search functionality for users to find specific documents or information within their pet profiles. 

* FR15: The system shall support data export functionality, allowing users to download their pet’s documents and health reports. 

* FR16: The system shall include a feedback mechanism for users to submit suggestions or report issues with the software. 

* FR17: The system shall maintain a log of all user activities within the platform for auditing and security purposes. 

* FR18: The system shall be accessible from various web browsers and devices, ensuring responsive design for mobile users. 

* FR19: The system shall integrate with external veterinary databases for up-to-date health advice, where applicable. 

* FR20: The system shall comply with all relevant legal and regulatory requirements regarding data protection and veterinary advice. 

 

### 3.3. Usability requirements 

 

* UR01: The system shall ensure that new users can register and create a pet profile within five minutes, demonstrating the software’s effectiveness for quick onboarding. 

* UR02: The system shall enable users to find and access a specific pet health document within three clicks from the dashboard, ensuring efficiency in navigation. 

* UR03: The system shall achieve a user satisfaction score of at least 4.5 out of 5 on usability surveys, focusing on interface clarity, ease of use, and overall user experience. 

* UR04: The system shall provide help documentation and tooltips for all major features, ensuring users can learn to use new functionalities with minimal external assistance, thus enhancing the software’s self-explanatory nature. 

* UR05: The system shall provide an adaptive user interface that dynamically adjusts to both desktop and mobile platforms, ensuring that users can efficiently manage pet care tasks across devices with no loss in functionality or user experience.  

### 3.4. Performance requirements 

 

* PR01: The system shall support up to 1,000 simultaneous users without degradation of performance, ensuring availability during peak usage times. 

* PR02: The system shall handle the upload and retrieval of pet health documents, supporting file sizes up to 20MB per document, with the capability to store up to 10,000 documents daily. 

* PR03: The system shall process AI-driven health advice requests within 2 seconds under normal load conditions, ensuring timely feedback to users. 

* PR04: The system shall maintain a response time of less than 3 seconds for user interface actions under normal usage conditions, including data entry and navigation between screens. 

* PR05: The system shall achieve 99.9% uptime, excluding scheduled maintenance periods, to ensure reliable access for users managing pet care tasks. 

 

### 3.5. Logical database requirements 

 

* LDR01: The database shall categorize information into user profiles, pet profiles, health documents, appointment records, and AI advice logs to support various functions of the application. 

* LDR02: The system shall enable real-time access to pet health documents and daily access to AI advice logs, ensuring timely and frequent use of critical information. 

* LDR03: The database shall provide role-based access control, allowing pet owners full access to their profiles and selected access for veterinarians to view shared health documents. 

* LDR04: Data entities such as users, pets, health documents, and appointments shall have defined relationships: users to pets (one-to-many), pets to health documents (one-to-many), and pets to appointments (one-to-many), ensuring an organized and relational data structure. 

* LDR05: Integrity constraints will be enforced, including primary keys for user and pet IDs, foreign keys for document and appointment associations, and check constraints for data validity (e.g., pet age, appointment dates). Data retention policies will specify that user and pet profiles are retained indefinitely unless deleted by the user, while health documents and AI advice logs are archived after five years, adhering to privacy and data management standards. 

 

The choice of a five-year archive policy balances between the need to maintain historical health records for potential long-term care and analysis, and the practical considerations of database management, including storage optimization and cost management. This period aligns with common practices in data retention, recognizing that pet health information may retain its relevance over several years due to the lifespan of many pets and the potential for long-term health monitoring. 

 

 

### 3.6. Design constraints 

 

* DC01: The system must comply with data protection and privacy regulations, such as GDPR in Europe and CCPA in California, dictating how pet and user data is collected, stored, and processed. 

* DC02: The system shall be designed to operate within the confines of standard web browsers and mobile platforms, without requiring proprietary software or hardware. 

* DC03: The interface and user experience design must adhere to accessibility standards, such as WCAG 2.1, ensuring usability for all users, including those with disabilities. 

* DC04: Integration with existing veterinary clinic software systems requires adherence to established data exchange formats and protocols, limiting customization options. 

* DC05: The system’s deployment architecture must be compatible with cloud services that comply with industry-standard security certifications and audits, such as ISO 27001, to ensure data security and reliability. 

 

These constraints guide the design and implementation phases to ensure that "Lassie's Care" meets legal, operational, and user experience standards while navigating technical and project limitations. 

 

## 4. Video 

https://youtu.be/SvJL-1Ts4MM 



  

 

 

## 5. Project management 

https://github.com/tomechava/Lassie-Care/wiki/Delivery-1  

 
 
