# Umleiten (WordWizard)
Software Requirements Specification

**Introduction**

Umleiten is proud to present our innovative education system, WordWizard, designed to help young children learn how to read. Our vision is to provide a tailored and engaging learning experience for children through the use of machine learning and natural language processing technologies. Our objectives are to improve children's reading skills, increase their fluency, and promote a love of reading.

The business need for our application arises from the Covid19 pandemic, which caused significant disruptions in education, particularly for younger children learning to read. As schools and libraries closed, children lost access to books and the opportunity to learn from teachers and peers. As a result, parents and guardians have been seeking alternative ways to support their children's reading development. Our application addresses this need by providing a user-friendly, engaging, and accessible platform for young children to learn to read from the comfort of their homes.

The scope of our project includes designing and developing a web-based application that utilises machine learning and natural language processing technologies to provide a tailored learning experience for young children. The application will feature a simple and effective user interface, enabling children to easily navigate the program and learn at their own pace. It will also include a system for tracking progress, identifying errors in pronunciation or comprehension, and providing feedback and guidance to improve reading skills. Finally, the application will offer a badge system to incentivize children to continue learning and improving their reading skills.

## User characteristics:
There will be two main users of WordWizard: children learning to read and their parents/guardians.

Young children (ages 5-10) - This is the primary user group of the system. The purpose of the system is to help children learn how to read and improve their reading skills through a series of short passages, each carefully calibrated to their level. The system uses machine learning and natural language processing technologies to provide a tailored and engaging learning experience.

Parents/guardians - The purpose of the system for parents is to provide a tool to support their children's reading development at home. Parents can use the system to monitor their child's progress, view reports and analyses on their child's performance, and provide additional support and guidance as needed.

## User story: 

### User stories for children:
* As a child user, I want to have a fun and interactive learning experience, so I enjoy practising reading.
* As a child user, I want the system to provide engaging visuals and animations so that I feel excited and motivated to learn.
* As a child user, I want the system to provide clear and understandable instructions, so that I can easily follow along and complete exercises
* As a child user, I want the system to give me positive reinforcement and rewards when I make progress, to encourage me to continue learning and complete the exercises.
* As a child user, I want the system to have a "read aloud" feature that can pronounce difficult words or sentences for me so that I can improve my pronunciation and fluency.
* As a child user, I want to be able to practice words that I particularly struggle with, so that I can master them.
* As a child user, I want to be able to customize my reading experience based on my specific needs.

### User stories for parents:
* As a parent, I want to be able to monitor my child's progress and track their improvement in reading skills, so that I can assess their development.
* As a parent, I want the system to provide me with reports and insights into my child's strengths and weaknesses in reading so that I can provide targeted support.
* As a parent, I want the system to allow multiple child profiles so that each of my children can have their own personalized learning experience.
* As a parent, I want the system to provide regular progress updates and achievements for my child so that I can celebrate their milestones and encourage their reading journey.


# Functional requirements:

## Use cases

### Use Case 01: Badge Rewards for Completed Milestones and Lessons

**Actors:** 
Child User: the person who will be reading the passage

**Description:** 
The child user wants to earn badges for completing milestones and lessons in WordWizard.

**Pre-Conditions:**
The child user is logged in to the WordWizard system.

**Post-Conditions:**
The child user receives a badge for completing a milestone or lesson.

**Service Contract:**
The system tracks the child's progress and awards a badge accordingly.

**Normal Flow:**
1. Child user completes a milestone, such as adding 10 words to their vocabulary dictionary or completing a set of lessons at a particular reading level.
2. The system awards a badge.
3. The system displays a notification of the milestone that they completed.
4. The child user can view earned badges in their progress reports.

**Alternative Flow:**
- If the system is unable to award a badge due to technical issues or other errors, the system logs the error and informs the child user with an error message.
- The child user can try completing the milestone or lesson again.

### Use Case 02: Vocabulary Builder

**Actors:** 
Child User
Vocabulary Service

**Description:** 
The child user reads a passage in WordWizard and comes across a word that they are unfamiliar with. The child clicks the "help" button next to the word and the system defines the word. The child can then choose to add the word to their personal vocabulary dictionary.

**Preconditions:**
The child user is logged in to the WordWizard system.
The child user is reading a passage.

**Post-Conditions:**
The child user has the definition of the word and the option to add it to their vocabulary dictionary.

**Normal Flow:**
1. Child user clicks the "help" button next to the word they are unfamiliar with.
2. The system retrieves the definition of the word from the Vocabulary Service.
3. The system displays it to the child user.
4. The word is automatically added to the child user's vocabulary dictionary.

**Alternative Flow:**
- If the Vocabulary Service is unavailable, the system displays a message to the child user indicating that the service is currently unavailable and provides a link to further assistance.
- If the system cannot find the definition of the requested word in the Vocabulary Service, the system displays a message to the child user indicating that the definition is not available and provides a link to further assistance.

### Use Case 03: Text-to-Speech

**Actors:** 
Child User
Text-to-Speech Service

**Description:** 
The child user is reading a passage in WordWizard and comes across a word that they are uncertain about how to pronounce. The child clicks the "help" button next to the word and the system sends a request to the Text-to-Speech Service to provide the correct pronunciation.

**Preconditions:** 
The child user is logged in to the WordWizard system.
The child user is reading a passage.

**Post-Conditions:**
The Text-to-Speech Service provides the correct pronunciation of the word to the child user.

**Normal Flow:**
1. The child user clicks the "help" button next to the word they are uncertain about.
2. The system sends a request to the Text-to-Speech Service to provide the correct pronunciation.
3. Text-to-Speech Service provides the correct pronunciation of the word to the child user.

**Alternative Flow:**
- If the Text-to-Speech Service is unavailable, the system displays a message to the child user indicating that the service is currently unavailable and provides a link to further assistance.
- If the system cannot find the requested word in the Text-to-Speech Service, the system displays a message to the child user indicating that the word is not available and provides a link to further assistance.

### Use Case 04: Reading a passage at the user's reading level

**Actors:**
User: the person who will be reading the passage.
Performance Service: To adjust difficulty based on user performance.
Speech-to-text Service: “Listen” to what the user is reading.

**Description:**
This use case describes the process of selecting and reading a passage at the user's reading level. The user will be able to customize the text size and have the option of highlighting words as they are read. The system will also adjust the difficulty level based on the user's progress and save progress for each user.

**Preconditions:**
The user is logged into the system.
The user has selected the reading level.
The user has selected the passage.

**Post-Conditions:**
The user has completed reading the passage.
The user's progress is saved.

**Normal Flow:**
1. The user selects "Read" from the menu.
2. The user selects the reading level.
3. The system customizes text based on the user's preference.
4. The system displays the text for the user to read.
5. The user starts reading the passage.
6. The Speech-to-Text service listens to the words that are read by the user.
7. The system highlights words as they are read.
8. The user completes the reading passage.
9. The Performance Service adjusts the difficulty level based on the user's progress.
10. The system saves the user's progress.

**Alternative Flow:**
- If the user encounters an issue while reading, they can choose to:
  - Go back to the previous page.
  - Adjust the text size or difficulty level.
  - Seek assistance from a teacher or tutor.

### Use Case 05: Tracking user progress through the passage

**Actors:**
User: the person who will be reading the passage.
Performance Service: Track the user through the passage.
Speech-to-Text Service: To Track the user through the passage and detect mistakes.

**Description:** 
The system tracks the user's progress through a reading passage and provides visual feedback on their progress and errors made.

**Preconditions:**
The user has selected a passage to read.
The system has customized the text size and difficulty level based on the user's preferences.

**Post-conditions:**
The system saves the user's progress, including errors made and time taken to read the passage.

**Normal Flow:**
1. The system displays a moving cursor or highlighter to show the user's progress through the passage.
2. The Speech-to-Text Service is actively detecting pronunciation mistakes.
3. If the user makes an error, the system indicates the word where the error was made.
4. The system tracks the time taken to read the passage.

### Use Case 06: Notifying the user of incorrect words:**

**Actors:**
User: the person who will be reading the passage.
Vocabulary Service: To add incorrect words to the vocabulary dictionary.
Speech-to-Text Service: To highlight and detect incorrect words.
Text-to-Speech Service: To Provide correct feedback on an incorrect word.

**Description:** 
The system notifies the user of incorrectly read words during the reading of a passage, provides feedback on the correct pronunciation or meaning of the word, allows the user to retry reading the word, adds incorrect words to a list for the child to practice more, and removes words from the list when the child reads it correctly.

**Preconditions:** 
The user is reading a passage.
The system has identified an incorrect word.

**Post-Conditions:** 
The system provides feedback on the correct pronunciation or meaning of the word.
Allows the user to retry reading the word.
Updates the list of words in the vocabulary dictionary to practice.

**Normal Flow:**
1. The Speech-to-Text Service detects an incorrect word during reading.
2. The Speech-to-Text Service highlights the incorrect word.
3. The system allows the user to retry reading the word.
4. The system provides the option for the user to add incorrect words to a dictionary for the child to practice more.
5. The system provides feedback on the correct pronunciation or meaning of the word using the Text-to-Speech Service.

### Use Case 07: Assisting with learning or pronouncing the words that the user got wrong

**Actors:**
User: the person who will be reading the passage.
System: The WordWizard system.
Text-To-Speech Service: To give the correct pronunciation of a word.
Performance Service: Adjusts the assistance based on the user’s performance.

**Description:** 
The system assists the user with learning or pronouncing the words that the user got wrong.

**Preconditions:** 
The user has completed reading the passage.
The system has identified the incorrect words.

**Post-Conditions:**
The user receives assistance from the system to learn or pronounce the words correctly.

**Normal Flow:**
1. The system identifies the incorrect words.
2. The system provides the Text-To-Speech Service to give the correct pronunciation.
3. The system offers tips or advice on how to improve pronunciation or understanding.
4. The system uses the Performance Service to keep track of the user's progress and adjusts assistance based on their needs.

### Use Case 08: Tracking user data and providing insights

**Actors:**
User: the person who will be reading the passage.
System: The WordWizard system.
Parent: The Parent of the Child user.
Performance Service: Collects user data. Generates Insights.

**Description:** 
The system tracks user data and provides insights into their reading progress and performance.

**Preconditions:**
The user has completed reading a passage.

**Post-Conditions:**
The system has collected and analyzed data and provided insights to the user.

**Normal Flow:**
1. The system collects data on the user's reading progress and performance.
2. The system displays insights in an easy-to-understand format, such as graphs or charts.
3. The system provides personalized feedback on areas of improvement.
4. The system suggests activities or exercises to help the user improve their reading skills.
5. The parent user can view advanced insights about the child's progress.

### Use Case 09: Strong authentication system with multiple roles per account

**Actors:**
User: the person who will be reading the passage.
Parent: The Parent of the Child user.
Authorization Service: To verify log-in credentials.

**Description:**
The use case involves providing a strong authentication system that allows users to sign up for an account and securely store their information. The system should also offer a secure login system to ensure the user's data is protected. Additionally, multiple roles per account should be implemented to allow parents to monitor and control app usage. The system should also ensure compliance with data privacy regulations and policies to protect user privacy.

**Preconditions:**
Users must have access to the app and the internet.

**Post-Conditions:**
The user's information is securely stored.
The user can access the app with the appropriate role.

**Normal Flow:**
1. Parent User creates accounts with personal information.
2. Users provide login credentials for the created account.
3. The system verifies the login credentials using the Authorization Service and logs the user in with the appropriate role.
4. Parent Users can monitor and control app usage for their children.

**Alternative Flow:**
- Users can also choose to reset their password or recover their account if they forget their login credentials.
- If there is an issue with the login process or authentication service, the system should display an error message and provide assistance to resolve the issue.

### Use Case 10: Reporting and handling inappropriate content

**Actors:**
User: the person who will be reading the passage.
System: The WordWizard system.
Moderation Service: To detect and handle inappropriate content.
Support Team: To handle reported content.

**Description:**
This use case describes the process of reporting and handling inappropriate content within the WordWizard system. Users can report any content they deem inappropriate, and the system will take appropriate actions to address the issue.

**Preconditions:**
The user has encountered inappropriate content within the WordWizard system.

**Post-Conditions:**
The inappropriate content is reported and handled accordingly.

**Normal Flow:**
1. The user encounters inappropriate content within the WordWizard system.
2. The user reports the content by using the provided reporting feature.
3. The Moderation Service detects and reviews the reported content.
4. If the content is confirmed as inappropriate, the Moderation Service takes appropriate actions, such as removing the content or issuing a warning.
5. The Support Team is notified of the reported content and takes further actions if necessary.
6. The user receives a notification or acknowledgement of their report.

**Alternative Flow:**
- If the Moderation Service is unavailable or encounters an error, the system should log the issue and inform the Support Team to handle the reported content manually.
- If the reported content is not confirmed as inappropriate, the system should provide feedback to the user and explain the decision.
- The system should ensure user privacy and not disclose the identity of the reporter to other users.

# Requirements

## Reading a passage at the user's reading level

### Functional Requirements:
1. The system shall allow the user to select a passage to read from a list of passages.
2. The system shall allow the user to customize the text size.
3. The system shall display the selected passage on the screen.
4. The system shall adjust the difficulty level of the passages based on the user's progress.
5. The system shall save progress for each user.

## Tracking user progress through the passage

### Functional Requirements:
1. The system shall display a moving cursor or highlighter to show the user's progress.
2. The system shall indicate where the user made errors by highlighting the words or sentences.
3. The system shall track the time taken to read the passage.

## Notifying the user of incorrect words

### Functional Requirements:
1. The system shall indicate the incorrect word with an error message or notification.
2. The system shall provide feedback on the correct pronunciation or meaning of the word.
3. The system shall allow the user to retry reading the word.

## Assisting with learning or pronouncing the words that the user got wrong

### Functional Requirements:
1. The system shall provide Text-To-Speech technology to help with pronunciation.
2. The system shall offer tips or advice on how to improve pronunciation or understanding.
3. The system shall keep track of the user's progress and adjust assistance based on their needs.

## Tracking user progress and providing insights

### Functional Requirements:
1. The system shall collect data on the user's reading progress and performance.
2. The system shall display insights in an easy-to-understand format, such as graphs or charts.
3. The system shall provide personalized feedback on areas of improvement.
4. The system shall suggest activities or exercises to help the user improve their reading skills.

## Implementing a badge system to reward progression

### Functional Requirements:
1. The system shall provide badges or rewards to motivate the user.
2. The system shall provide feedback on how the user can earn new badges or rewards.
3. The system shall celebrate the user's progress through visual or auditory feedback.

## Strong authentication system with multiple roles per account

### Functional Requirements:
1. The system shall allow users to sign up for an account and securely store their information.
2. The system shall offer a secure login system to ensure the user's data is protected.
3. The system shall implement multiple roles per account to allow parents to monitor and control the app usage.
4. The system shall ensure compliance with data privacy regulations and policies to protect user privacy.

## Vocabulary Dictionary for users to review words

### Functional Requirements:
1. The system shall add new words that the user learns to their vocabulary dictionary.
2. The system shall allow the user to search for words in the dictionary.
3. The system shall allow the user to see the definition of words in the dictionary.

## Practice List for users to practice words

### Functional Requirements:
1. The system shall add words that the user struggles with to the practice list.
2. The system shall allow the user to practice the words and help them with the pronunciation of the words.
3. The system shall remove the word once the user has mastered it.

# Subsystems

## Subsystem 1: Badge Rewards and Milestones

This subsystem handles the implementation of a badge and milestone system to reward users for their achievements and progress in mastering words.

## Subsystem 2: Vocabulary Builder

The Vocabulary Builder subsystem focuses on helping users expand their vocabulary. It provides a collection of words, allowing users to learn new words and their definitions.

## Subsystem 3: Word assistance using Text-to-Speech

This subsystem integrates Text-to-Speech functionality to assist users in proper word pronunciation.

## Subsystem 4: Level Matched Reading

The Level Matched Reading subsystem ensures that users are presented with reading materials appropriate for their skill level. It analyzes user performance, assesses their word mastery level, and delivers reading passages or articles that align with their proficiency.

## Subsystem 5: Progress Tracking

The Progress Tracking subsystem monitors and records users' progress throughout the WordWizard system. It keeps track of completed levels, achievements, learning milestones, and other relevant metrics.

## Subsystem 6: Incorrect word Notifications

This subsystem detects and notifies users when they pronounce or use a word incorrectly. It analyzes user input, compares it against correct pronunciation or word usage, and provides real-time feedback to help users improve their language skills and reduce errors.

## Subsystem 7: Learning and Pronouncing Assistance

The Learning and Pronouncing Assistance subsystem provides additional learning support to users. It may include tips, guidance, or audiovisual materials to assist in understanding word meanings, pronunciations, and usage.

## Subsystem 8: Tracking user data and insights

The Tracking User Data and Insights subsystem collects and analyzes user data to generate insights and patterns. It gathers information on user interactions, performance, preferences, and progress.

## Subsystem 9: Authentication with multiple roles

The Authentication with Multiple Roles subsystem manages user authentication and access control within the WordWizard system. It supports multiple user roles, such as students, teachers, or administrators, and ensures secure and authorized access to different system functionalities based on each role's permissions.

## Subsystem 10: User information management

The User Information Management subsystem handles the management of user profiles and related information. It allows users to create and update their profiles, customize their learning preferences, track their achievements, and manage their account settings.


# Service Contracts:

**1) Text-to-speech service:**
- Service description: This service provides the correct pronunciation of a word.
- Inputs: The input to this service is a text string representing the word that needs to be pronounced.
- Outputs: The output of this service is an audio file containing the pronunciation of the word.
- Quality requirements: The service should provide accurate and clear pronunciations of words with minimal delay.
- Constraints: The service must be able to handle a high volume of requests simultaneously.

**2) Speech-to-text service:**
- Service description: This service listens to what the user is reading and detects incorrect words by comparing them to a given text.
- Inputs: The input to this service is an audio file containing the user's speech.
- Outputs: The output of this service is a list of words that the user pronounced incorrectly.
- Quality requirements: The service should be able to accurately transcribe the user's speech and identify incorrect words with high precision.
- Constraints: The service should be able to handle a high volume of requests simultaneously.

**3) Pronunciation service:**
- Service description: This service adjusts the assistance given to the user based on their performance.
- Inputs: The input to this service is the user's previous performance data and their current progress.
- Outputs: The output of this service is a set of suggestions and tips on how to improve the user's pronunciation.
- Quality requirements: The service should be able to accurately assess the user's pronunciation and provide appropriate feedback to help them improve.
- Constraints: The service should be able to handle a high volume of requests simultaneously.

**4) Authorization service:**
- Service description: This service is responsible for authenticating users and managing access to the WordWizards system.
- Inputs: The input to this service is the user's login credentials.
- Outputs: The output of this service is a token that grants access to the WordWizards system.
- Quality requirements: The service should be able to securely authenticate users and manage access to the system.
- Constraints: The service should be able to handle a high volume of login requests simultaneously.

**5) Performance service:**
- Service description: This service collects user data, generates insights, and tracks the user's progress through the passage to adjust the difficulty level.
- Inputs: The input to this service is the user's performance data and the text that the user is reading.
- Outputs: The output of this service is a set of insights and suggestions on how to improve the user's reading performance.
- Quality requirements: The service should be able to accurately track the user's progress and provide appropriate feedback to help them improve their reading performance.
- Constraints: The service should be able to handle a high volume of requests simultaneously.

**6) Vocabulary service:**
- Service description: This service adds words that the user has mastered to the vocabulary dictionary and provides definitions of the words in the dictionary along with an option to listen to the pronunciation. This service is also responsible for adding words that the user struggles with (i.t.o. pronunciation) to the practice list.
- Inputs: The input to this service is a list of incorrect words that need to be added to the practice list as well as the list of correct words that need to be added to the vocabulary list.
- Outputs: The output of this service is a list of definitions and tips on how to pronounce the words in the vocabulary dictionary and in the practice list.
- Quality requirements: The service should be able to accurately define the words in the vocabulary dictionary and provide clear tips on how to pronounce them in the practice list.
- Constraints: The service should be able to handle a high volume of requests simultaneously.

# Architectural requirements

## Quality requirements:

**Security:** The system must ensure the confidentiality and integrity of user data, as it will be storing information on young children. The system must have strong authentication and authorization mechanisms to prevent unauthorised access.
**Privacy:** The system must comply with all regulations as per the Protection of Personal Information (POPI) Act. A privacy policy complying with these regulations must be agreed to by the user before they may use the product. In compliance with these regulations, the user must be able to retrieve any personal data stored by the system, upon request, and they must also be able to delete their account and all the relevant personal data.
**Usability:** The system must have a simple and intuitive user interface, suitable for young children. The design of the system should consider the cognitive abilities of children and should be aesthetically appealing to them. The system should be easily navigable with clear instructions and include features such as progress tracking and feedback.
**Performance:** The system must perform at an acceptable speed and responsiveness to ensure a positive user experience. The system should be able to handle multiple user sessions and large volumes of data without significant delays.
**Reliability:** The system must be reliable and available at all times. Any system downtime or service disruptions must be minimised and handled on time.
**Maintainability:** The system must be easy to maintain and support. Code should be well-documented and modular, with a consistent structure and naming convention. Any necessary updates or modifications should be easily implemented without causing significant downtime or disruptions.
## Architectural patterns

In the context of the Word Wizard system, several architectural patterns can be relevant to consider. Here are descriptions of some commonly used architectural patterns and their potential applicability to the Word Wizard system:

1. Layered Architecture: 
   This pattern organizes the system into multiple layers, where each layer has a specific responsibility and interacts with adjacent layers. In the Word Wizard system, a layered architecture can be employed to separate concerns such as the user interface layer, business logic layer, and data access layer. This promotes modularity, reusability, and easier maintenance of the system.

2. Client-Server Architecture: 
   This pattern involves dividing the system into client applications and server applications that communicate over a network. In the Word Wizard system, the client can be the user interface application that interacts with the server-side components responsible for processing and providing word-related functionalities. This pattern enables scalability, allows for centralized control and management, and supports client applications on different platforms.

3. Microservices Architecture: 
   This pattern decomposes the system into small, loosely coupled, and independently deployable services that communicate with each other through APIs. In the Word Wizard system, different functionalities like spell-checking, synonym lookup, and grammar correction can be implemented as separate microservices. This pattern offers flexibility, scalability, and easier maintenance of individual services.

4. Event-Driven Architecture: 
   This pattern focuses on the production, detection, and consumption of events that trigger actions within the system. In the Word Wizard system, events can be generated when a user enters or modifies text, and these events can be processed by various components to perform tasks like spell-checking or generating suggestions. This pattern enables loose coupling, extensibility, and asynchronous processing.

5. Model-View-Controller (MVC): 
   This pattern separates the system into three interconnected components: the model (data and business logic), the view (user interface), and the controller (handles user input and orchestrates interactions between the model and view). In the Word Wizard system, the MVC pattern can be applied to separate the user interface from the underlying logic and data processing, facilitating modularity and easier maintenance.

6. Service-Oriented Architecture (SOA): 
   This pattern focuses on building the system as a collection of services that are loosely coupled, independent, and self-contained. In the Word Wizard system, different functionalities can be encapsulated within services, such as spell-checking service, grammar correction service, or language translation service. This pattern promotes reusability, interoperability, and flexibility.

It's important to note that the choice of architectural patterns depends on various factors, including system requirements, scalability needs, development team expertise, and available technologies. It's recommended to carefully evaluate and select the architectural patterns that best align with the specific needs and goals of the Word Wizard system.

## Design patterns

The choice of design patterns depends on various factors, including the programming languages, frameworks, and requirements. We will base the selection of design patterns on these factors. Some ideas for design patterns include a factory pattern to generate the text the user reads, a facade pattern to provide a simple interface and hide the underlying subsystems, or a strategy pattern to adjust the difficulty of the reading level.

## Constraints

Constraints are limitations or restrictions that can impact the design and implementation of a system. Some of the constraints that are relevant to the Word Wizard system include:

1. **Time:** 
   There may be time constraints in terms of delivering the system within a specific timeline. This could impact the design and development of the system, as well as the testing and quality assurance process.

2. **Resources:** 
   Constraints on resources such as hardware, software, and personnel may impact the design and development of the system. The system may need to be designed with scalability in mind so that it can handle an increase in users over time.

3. **Security:** 
   The system needs to be designed with security in mind, with appropriate measures in place to protect user data and prevent unauthorized access. This may include encryption of data in transit and at rest, as well as access controls and user authentication.

4. **Compatibility:** 
   The system needs to be compatible with different platforms, devices, and web browsers. Compatibility constraints may impact the design and development of the system, as well as the testing and quality assurance process.

5. **Budget:** 
   Budget constraints may impact the resources available for the design, development, and testing of the system. The system may need to be designed with cost-effectiveness in mind, using open-source technologies where possible to reduce licensing costs.

6. **Accessibility:** 
   The system needs to be accessible to users with disabilities, complying with accessibility standards such as the Web Content Accessibility Guidelines (WCAG). This may impact the design and development of the user interface, as well as the testing and quality assurance process.

7. **Regulatory compliance:** 
   The system needs to comply with relevant regulations, such as data protection laws and regulations around accessibility. This may impact the design and development of the system, as well as the testing and quality assurance process.

## Technology requirements

The technology requirements for the Word Wizard system can be categorized into several areas:

### Front-end Frameworks

- Angular: A popular TypeScript-based open-source framework for building scalable and efficient web applications.
- Ionic: A powerful open-source framework for building cross-platform mobile applications using web technologies such as HTML, CSS, and JavaScript.

### Back-end Frameworks

- Django: A high-level Python web framework for rapid development and clean, pragmatic design.

### Database

- PostgreSQL: A powerful, open-source object-relational database system known for its reliability, scalability, and performance.
- Firebase: A popular cloud-based NoSQL database and backend service for building web and mobile applications.

### Cloud Services

- AWS: A comprehensive and flexible cloud computing platform provided by Amazon that offers a wide range of services for computing, storage, and databases.
- Firebase: A cloud-based mobile and web application development platform that offers a suite of tools and services for building, testing, and deploying applications.

### Testing Frameworks

- Cypress: A popular JavaScript end-to-end testing framework for web applications that runs in the browser.
- Jest: A JavaScript testing framework used for unit testing and integration testing of React applications.
- Postman: A collaboration platform for API development that simplifies each step of building an API and streamlines collaboration.

### Version Control

- Git: A free and open-source distributed version control system that helps manage and track changes in source code during software development.

### Alternative Technologies

Alternative technologies that could have been considered for the Word Wizard system:

- React: instead of Angular, we could have used the popular JavaScript framework React for building the front end of the application.
- Vue.js: another popular JavaScript framework that could have been used instead of Angular or React.
- Xamarin: instead of using Ionic for building the mobile app, we could have used the cross-platform app development framework Xamarin, which is based on C# and .NET.
- Google Cloud: as an alternative to AWS, we could have used the Google Cloud Platform for hosting our application and managing the backend infrastructure.
- Ruby on Rails: instead of using Django for the backend, we could have used the popular web framework Ruby on Rails, which is written in Ruby.
- MySQL: instead of PostgreSQL or Firebase, we could have used the open-source relational database management system MySQL for storing and managing our data.
- Selenium: instead of Cypress, we could have used Selenium, another popular testing framework for web applications.
- SoapUI: as an alternative to Postman, we could have used SoapUI, a tool for testing and validating REST and SOAP APIs.
