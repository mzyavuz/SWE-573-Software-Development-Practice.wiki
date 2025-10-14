Page:
[Requirements Elicitation and Analysis](https://github.com/mzyavuz/SWE-573-Software-Development-Practice/wiki/The-Hive-Project/#requirements-elicitation-and-analysis)
<br>1)[Requirements Discovery](https://github.com/mzyavuz/SWE-573-Software-Development-Practice/wiki/The-Hive-Project/#1-requirements-discovery)
<br>2)[Requirements Classification and Organization](https://github.com/mzyavuz/SWE-573-Software-Development-Practice/wiki/The-Hive-Project/_edit#2-requirements-classification-and-organization)
<br>3)[Requirements Prioritization and Negotiation](https://github.com/mzyavuz/SWE-573-Software-Development-Practice/wiki/The-Hive-Project/#3-requirements-prioritization-and-negotiation)
<br>4)[Requirements Specification](https://github.com/mzyavuz/SWE-573-Software-Development-Practice/wiki/The-Hive-Project/#4-requirements-specification)

# Requirements Elicitation and Analysis

<img width="380" height="276" alt="Screenshot 2025-10-03 at 15 31 59" src="https://github.com/user-attachments/assets/771cd846-63fc-4986-b564-58764207190c" />

## 1) Requirements Discovery
In order to discover requirements, at first the stakeholders should be defined. For this project, the stakeholders are:
1) Users (neighbors)
   <br>a) Providers (The user who offers)
   <br>b) Consumers (The user who requests)
<br>Note:_Both can(should) be the same user_
3) Admins (Moderator)
4) Commons
5) Developers

Let's think about the stakeholders' needs.
1) Users (neighbors)
 - Users should have given certain amount of time unit when they register.
 - Users should be able update their profile.
 - Users should be able to search "Offers" and "Needs" by filtering them with tags, dates, days and their values in hours. 
 - Users should be able to see all or filtered "Offers" and "Needs" on the map of their neighborhood and change the range of the map.
 - Users should be able to see their current TimeBank balance (hours earned and hours available to spend) prominently in their profile and dashboard.
 - Users should be able to report another user or a specific "Offer"/"Need" for violating community guidelines.

<br>

a) Providers (The user who offers) <br>
  - Providers should be able to create "Offers", label this "Offers" by selecting a semantic tag, update and delete their "Offers".
  - Providers should be able to accept "Needs" of the consumers.
  - Providers should be able to suggest a new semantic tag name.
  - When a provider accepts a "Need," the platform should automatically facilitate a private messaging channel between the provider and consumer to coordinate details (location, timing, etc.).
  - Providers should be able to evaluate the consumer after completing him/her "Need". 
  - After providers complete a "Need", they should fill out a survey about the "Need's" difficulty level, the relevance of the completed work to the original "Need" and the accuracy of its estimated time. Then, the specified number of TimeBank hours for that "Need" must be added to the provider's TimeBank balance.
  - Providers should be able to set a "Available/Unavailable" status on their "Offers" to temporarily pause incoming requests without deleting the offer.


<br>

  b) Consumers (The user who requests)
  - Consumers should be able to decide whether their "Offers" can be accepted directly or must first be approved by them.
  -  When a consumer creates a "Need," the specified number of TimeBank hours in their account must be temporarily reserved (locked).
  - Consumers must define the latest date of a "Need". After that day, all reserved TimeBank hours for that "Need" must be released (unlocked) and must return to the consumer's TimeBank balance. Then, the "Need" must be passive (expired).
  - If a consumer rejects requests from a _certain number_ of providers in a row, the "Need" will be deleted and the consumer will be banned for a _short period of time_.
  - Consumers should receive a notification and must confirm the completion of a "Need" before the TimeBank hours are transferred from their account to the provider's.
  - Consumers should be able to evaluate the provider after she/he completes their "Needs".

3) Admins (Moderators)
- Admins should be able to see a list of all users, consumers and providers.
- Admins should be able to see a list of all (active and passive) "Offers" and "Needs". 
- Admins should be able to add, edit and delete semantic tags.
- Admins should be able to make deactivate "Offers" or "Needs" by making a statement to the user.
- Admins should be able to see all evaluations and should be able to ban any user.
- Admins should be able to send a formal warning to a user before enacting a ban, with a clear reason for the warning.
- Admins should be able to see a dashboard of key platform metrics: total active exchanges, ratio of "Offers" to "Needs," average TimeBank balance, and reports of guideline violations.

4) Commons
- Admins should be able to create categories and sub-forums for the community forum.
- Users should be able to create new discussion threads within a forum category and reply to existing threads (comments).
- Users should be able to upload images and videos from their computer and/or cloud storages in their posts.
- Users should be able to link directly to a specific "Offer" or "Need" from the Service Map within a forum post.
- Users should be able to tag their forum posts with the platform's existing semantic tags.
- Users should be able to search to find threads and posts by keyword, author, or tag.
- Users should have a personal activity feed showing recent posts from threads they are participating in or forums they follow.
- Users should be able to display a global view of the most recently active threads across the entire Commons.
- Users must be able to "report" a forum post or comment to moderators for violating community guidelines.
- Admins should be able to see a list of reported contents.
- Users should be able to edit or delete their own posts and comments within a reasonable time limit to correct mistakes.

5) Developers
- Developer must build a system that users can sign up, create "Offers" and "Needs", and find each other using the map and filters.
- Developer must implement the TimeBank system so hours are securely tracked, reserved for active requests, and transferred upon completed exchanges.
- Developer must create user roles with different permission levels in the database and ensuring the admin panel interface changes based on these roles (At first, there is only Admin role).
- Developer must create the system by protecting private user data and passwords.
- Developer must ensure the system correctly saves and retrieves information without errors or data loss during core operations. (Developer must test the core operations)
- Developer should design the code in a way that allows for future features to be added without a complete rebuild.
- Developer should add extra features only after the main system is perfectly functional.


## 2) Requirements Classification and Organization

### Create a Master List and Annotate

**Action:** Copy all your requirements and paste below. As you go through them, annotate them.
> What to Look For:
> <br>**Ambiguity:** Highlight vague terms. Mark these for clarification.
> <br>**Duplication:** Note if the same requirement appears in different sections.
> <br>**Conflict:** Check if any requirements contradict each other.
> <br>**Scale:** Identify nouns and verbs. The nouns are your potential data entities, and the verbs are your potential system functions.

- Users should have given ***certain amount of time unit*** when they register. (Ambiguity)
- Users should be able update their profile.
- Users should be able to search "Offers" and "Needs" by filtering them with tags, dates, days and their values in hours. 
- Users should be able to see all or filtered "Offers" and "Needs" on the map of their neighborhood and change ***the range of the map***. (Ambiguity)
- Users should be able to see their current TimeBank balance (hours earned and hours available to spend) in their profile and dashboard.
- Users should be able to report another user or a specific "Offer"/"Need" for violating community guidelines.
- Providers should be able to create "Offers", label this "Offers" by selecting a semantic tag, update and delete their "Offers".
- Providers should be able to accept "Needs" of the consumers.
- Providers should be able to suggest a new semantic tag name.
- When a provider accepts a "Need," the platform should automatically facilitate a private messaging channel between the provider and consumer to coordinate details (location, timing, etc.).
- Providers should be able to evaluate the consumer after completing him/her "Need". 
- After providers complete a "Need", they should fill out a survey about the "Need's" difficulty level, the relevance of the completed work to the original "Need" and the accuracy of its estimated time. Then, the specified number of TimeBank hours for that "Need" must be added to the provider's TimeBank balance.
- Providers should be able to set a "Available/Unavailable" status on their "Offers" to temporarily pause incoming requests without deleting the offer.
- Consumers should be able to decide whether their "Offers" can be accepted directly or must first be approved by them.
-  When a consumer creates a "Need," the specified number of TimeBank hours in their account must be temporarily reserved (locked).
- Consumers must define the latest date of a "Need". After that day, all reserved TimeBank hours for that "Need" must be released (unlocked) and must return to the consumer's TimeBank balance. Then, the "Need" must become passive (expired).
- If a consumer rejects requests from a ***certain number*** of providers in a row, the "Need" will be deleted and the consumer will be banned for a ***short period of time***. (Ambiguity)
- Consumers should receive a notification and must confirm the completion of a "Need" before the TimeBank hours are transferred from their account to the provider's.
- Consumers should be able to evaluate the provider after she/he completes their "Needs".
- Admins should be able to see a list of all users, consumers and providers.
- Admins should be able to see a list of all (active and passive) "Offers" and "Needs". 
- Admins should be able to add, edit and delete semantic tags. Also, admins should be able to see the suggested tag names by users.
- Admins should be able to make deactivate "Offers" or "Needs" by making a statement to the user.
- Admins should be able to see all evaluations and should be able to ban any user.
- Admins should be able to send a formal warning to a user before enacting a ban**, with a clear reason for the warning. 
> (These two requirements above can be combined)
- Admins should be able to see a dashboard of key platform metrics: total active exchanges, ratio of "Offers" to "Needs," average TimeBank balance, and reports of violations.
- Admins should be able to create categories and sub-forums for the community forum.
- Users should be able to create new discussion threads within a forum category and reply to existing threads (comments).
- Users should be able to upload images and videos from their computer and/or cloud storages in their posts.
- Users should be able to link directly to a specific "Offer" or "Need" from the Service Map within a forum post.
- Users should be able to tag their forum posts with the platform's existing semantic tags.
- Users should be able to search to find threads and posts by keyword, author, or tag.
- Users should have a personal activity feed showing recent posts from threads they are participating in or forums they follow.
- Users should be able to display a global view of the most recently active threads across the entire Commons.
- Users must be able to "report" a forum post or comment to moderators for violating community guidelines.
- Admins should be able to see a list of reported contents.
- Users should be able to edit or delete their own posts and comments within ***a reasonable time limit*** to correct mistakes. (Ambiguity)
- Developer must build a system that users can sign up, create "Offers" and "Needs", and find each other using the map and filters.
- Developer must implement the TimeBank system so hours are securely tracked, reserved for active requests, and transferred upon completed exchanges.
- Developer must create user roles with different permission levels in the database and ensuring the admin panel interface changes based on these roles (At first, there is only Admin role).
- Developer must create the system by protecting private user data and passwords.
- Developer must ensure the system correctly saves and retrieves information without errors or data loss during core operations. (Developer must test the core operations)
- Developer should design the code in a way that allows for future features to be added without a complete rebuild.
- Developer should add extra features only after the main system is perfectly functional.

1. List of Potential Data Entities (from Nouns):

User, Profile, Provider, Consumer, Admin, Offer, Need, Service, Semantic Tag, TimeBank Balance, Transaction, Reserved Hours, Map, Location, Range, Evaluation, Survey, Report, Forum, Category, Thread, Post, Comment, Notification, Message

2. List of Potential System Functions (from Verbs):

Register, Update, Search, Filter, View on Map, Create Offer, Create Need, Accept Need, Suggest Tag, Reserve Hours, Transfer Hours, Release Hours, Evaluate Provider, Evaluate Task(Completed Need), Complete Survey, Report Content, Create Thread, Reply to Post, Upload Image, Link to Offer, Ban User, Deactivate Offer, View Dashboard

### Identify and Define Key Entities

**Action:** Extract the core "things" or concepts your system manages. This is the start of your data model.

* Neighbor (not Signed User)
* Users (Providers, Consumers, Admins)
* Service (Offers and Needs)
* Semantic Tag
* TimeBank (Unit, Transactions)
* Forum (Discussion Thread, Post, Comments)
* Report
* Notification / Message
* Evaluation / Survey

### Create a Glossary

**Action:** Define your key terms. This is the single most important thing you can do to eliminate ambiguity.

| Key Term | Definition |
| ---- | ------- |
| Neighbor | Non-registered person on the platform. (Anonymous user)|
| User     | Any individual registered on the platform. |
| Provider | A User who creates an Offer or has accepted a Need from a Consumer.|
| Consumer | A User who creates a Need |
| Admin (Moderator) | A User with elevated privileges responsible for overseeing the platform, managing content, and enforcing community guidelines.  |
| Offer | A declaration by a Provider of a service they are willing to perform for the community in exchange for TimeBank Hours.  |
| Need | A request by a Consumer for a specific service. (Creating a Need requires reserving TimeBank Hours) |
| Active Need | A Need that is visible on the map and can be accepted by a Provider. It becomes "Inactive" when expired, completed, deleted, or deactivated by the owner.|
| Service | The overarching concept for an Offer or a Need. |
| Service Map | The interactive, filterable map at the heart of the platform where all active Offers and Needs are displayed.  |
| Semantic Tag | A keyword or label (e.g., cooking, tutoring, companionship, errands, storytelling) used to categorize and filter Offers, Needs, and forum posts. |
| TimeBank | The platform's currency system where all exchanges are measured in hours of service. (Non-monetary value)|
| TimeBank Hour | A unit representing one hour of service. (Currency of the platform) |
| Available Balance |  The number of TimeBank Hours a User currently has available to spend on Needs. |
| Total Balance | The User's both available and reserved TimeBank Hours. |
|Reserved Hours (Locked) | TimeBank Hours temporarily deducted from a Consumer's Available Balance to guarantee payment for an active Need. |
| TimeBank Transaction | A record of the transfer of TimeBank Hours from a Consumer to a Provider upon successful completion of a Need.|
| The Commons | The community forums and discussion groups, representing the platform's shared social space.|
| Forum Category | A high-level section within The Commons (e.g., "Project Collaboration," "Storytelling Corner").|
| Discussion Thread | A conversation within a Forum Category, started by a single post.|
| Post | A single message within a Discussion Thread.|
| Comment | A respond for a post or thread |
|Private Messaging | A temporary, direct communication channel automatically created between a Provider and Consumer once a Need is accepted. |
|Completion Confirmation| The mandatory step where a Consumer verifies that a Need has been fulfilled satisfactorily.|
|Evaluation| Feedback provided by Consumer after a Need is completed.|
|Post-Completion Survey| A short, mandatory form the Provider fills out after completing a Need, assessing its difficulty, relevance, and time accuracy.|
|Report| Given information by a User to bring inappropriate content (an Offer, Need, or forum Post) or behavior to an Admin's attention.|
|Ban| A temporary or permanent revocation of a User's privileges to participate in exchanges, enacted by an Admin.|

### Choose a Grouping Strategy
_Use a model of the system architecture to identify sub-systems and associate requirements with each sub-system._

**Subsystem models**, which that show logical groupings of objects into coherent subsystems. These are represented using a form of class diagram with each sub-system shown as a package with enclosed objects. (Sommerville, 2011)

* User Management & Authentication
* The Service Map (Offers and Needs)
* Semantic Tags
* TimeBank Currency
* Community Forums
* Admin & Moderation Dashboard

### Organize Requirements by Subsytems
1. User Management & Authentication
* Users should have given certain amount of time unit when they register. (Ambiguity)
* Users should be able to update their profile.
* Developer must create user roles with different permission levels in the database and ensuring the admin panel interface changes based on these roles (At first, there is only Admin role).
* Developer must create the system by protecting private user data and passwords.
* Users should be able to report another user or a specific "Offer"/"Need" for violating community guidelines.
* Providers should be able to evaluate the consumer after completing him/her "Need".
* Consumers should be able to evaluate the provider after she/he completes their "Needs".
* After providers complete a "Need", they should fill out a survey about the "Need's" difficulty level, the relevance of the completed work to the original "Need" and the accuracy of its estimated time.
* When a provider accepts a "Need," the platform should automatically facilitate a private messaging channel between the provider and consumer to coordinate details (location, timing, etc.).
* If a consumer rejects requests from a certain number of providers in a row, the "Need" will be deleted and the consumer will be banned for a short period of time. (Ambiguity)

2. The Service Map (Offers and Needs)
* Users should be able to search "Offers" and "Needs" by filtering them with tags, dates, days and their values in hours.
* Users should be able to see all or filtered "Offers" and "Needs" on the map of their neighborhood and change the range of the map. (Ambiguity)
* Providers should be able to create "Offers", update and delete their "Offers".
* Providers should be able to accept "Needs" of the consumers.
* Providers should be able to set a "Available/Unavailable" status on their "Offers" to temporarily pause incoming requests without deleting the offer.
* Consumers should be able to decide whether their "Offers" can be accepted directly or must first be approved by them.
* Developer must build a system that users can sign up, create "Offers" and "Needs", and find each other using the map and filters.

3. Semantic Tags
* Providers should be able to suggest a new semantic tag name.
* Admins should be able to add, edit and delete semantic tags. Also, admins should be able to see the suggested tag names by users.
* Users should be able to tag their forum posts with the platform's existing semantic tags.
* Providers should be able to label their "Offers" by selecting a semantic tag.

4. TimeBank Currency
* Users should be able to see their current TimeBank balance (hours earned and hours available to spend) in their profile and dashboard.
* When a consumer creates a "Need," the specified number of TimeBank hours in their account must be temporarily reserved (locked).
* Consumers must define the latest date of a "Need". After that day, all reserved TimeBank hours for that "Need" must be released (unlocked) and must return to the consumer's TimeBank balance. Then, the "Need" must become passive (expired).
* Consumers should receive a notification and must confirm the completion of a "Need" before the TimeBank hours are transferred from their account to the provider's.
* After providers complete a "Need", the specified number of TimeBank hours for that "Need" must be added to the provider's TimeBank balance.
* Developer must implement the TimeBank system so hours are securely tracked, reserved for active requests, and transferred upon completed exchanges.

5. Community Forums
* Admins should be able to create categories and sub-forums for the community forum.
* Users should be able to create new discussion threads within a forum category and reply to existing threads (comments).
* Users should be able to upload images and videos from their computer and/or cloud storages in their posts.
* Users should be able to link directly to a specific "Offer" or "Need" from the Service Map within a forum post.
* Users should be able to search to find threads and posts by keyword, author, or tag.
* Users should have a personal activity feed showing recent posts from threads they are participating in or forums they follow.
* Users should be able to display a global view of the most recently active threads across the entire Commons.
* Users should be able to edit or delete their own posts and comments within a reasonable time limit to correct mistakes. (Ambiguity)
* Users must be able to "report" a forum post or comment to moderators for violating community guidelines.

6. Admin & Moderation Dashboard
* Admins should be able to see a list of all users, consumers and providers.
* Admins should be able to see a list of all (active and passive) "Offers" and "Needs".
* Admins should be able to make deactivate "Offers" or "Needs" by making a statement to the user.
* Admins should be able to see all evaluations and should be able to ban any user.
* Admins should be able to send a formal warning to a user before enacting a ban, with a clear reason for the warning.
* Admins should be able to see a dashboard of key platform metrics: total active exchanges, ratio of "Offers" to "Needs," average TimeBank balance, and reports of violations.
* Admins should be able to see a list of reported contents.

During Developing the Sub-Systems:
* Developer must ensure the system correctly saves and retrieves information without errors or data loss during core operations. (Developer must test the core operations)
* Developer should design the code in a way that allows for future features to be added without a complete rebuild.

After Developing the Sub-Systems:
* Developer should add extra features only after the main system is **perfectly** functional. (Ambiguity)

## 3) Requirements Prioritization and Negotiation
During the lecture (07.10.2025) we discussed the requirements (They were the questions but I wrote the answers):
- The consumers must choose the provider (Delete the related requirements that conflict with that)
- During negotiations providers and consumers should decide details (who brings violin, ingredients etc.)
- Providers should also add due date to their offers. (expiration date)
- Handshake should be done for both provider and consumer.
- Offers should be minimum one hour.
- Social Map should be prioritized area (neighborhood)
- Not verified profiles but they can add their documents about security issues.
- Non-registered users cannot report contents.
- The number of people doesn't affect the amount of received hours when a need completed.
- The nonlegal needs should be immediately reported and deleted. 
- Online services are allowed.
- Approval system after completed task (There is already a requirement written) Both provider and consumer should approve the completed task.
- Same verification should be done (email, phone etc.)
- Upper limit (10 hours). You cannot provide more hours.You have to offer need.
- Flag the user (not ban) before delete the user. Inform the person why you are doing that (Already a requirement includes it). Warning first, then ban second strike.
- There can be a super admin but doesn't have to be.
- Recommendation of tags are allowed (also have a requirement already).
- Semantic tags shouldn't be predefined. (So there are requirements conflicts with that, remove them)
- There can be different tags for the completed tasks. (not on time, perfect timing, perfect job etc.) 
> You can look different implementations of semantic tags.
- Don't add something ginormous to the project (the project will not be finished)

### New Requirements according to above statements:
<br>**Delete:** Consumers should be able to decide whether their "Needs" can be accepted directly or must first be approved by them.
<br>**New:**
- Consumers should be able to review applications from providers for their "Need" and select one to initiate an exchange.
- Providers should approve the consumer for their "Offers".
- Providers should be able to view "Needs" and submit an application to fulfill them.

**Change:** When a provider accepts a "Need," the platform should automatically facilitate a private messaging channel between the provider and consumer to coordinate details (location, timing, etc.).

**New:**
- The system should automatically facilitate a private messaging channel between the provider and consumer to coordinate details (location, timing, who brings the required materials etc.) when a provider accepts a "Need".
- The system should automatically facilitate a private messaging channel between the provider and consumer to coordinate details (location, timing, who brings the required materials etc.) when a consumer accepts an "Offer".

**New:**
- Providers should be able to set an expiration date for their "Offers".

**New:**
- All "Offers" and "Needs" should have a minimum value of one hour.

**Change:** Users should be able to see all or filtered "Offers" and "Needs" on the map of their neighborhood and change the range of the map. (Ambiguity)

**New:**
- Users should be able to see "Offers" and "Needs" on a map centered on their neighborhood by default.
- Users should be able to change the search range of the Map. (Ambiguity)

**New:**
- Users should be able to upload _optional_ documents to their profile for security or verification purposes.

**Delete:** Users should be able to report another user or a specific "Offer"/"Need" for violating community guidelines.

**New:**
- Logged-in users should be able to report another user or a specific "Offer"/"Need" for violating community guidelines.

**New:**
- The number of people involved in a task does not affect the amount of hours exchanged.

**New:**
- Admins should be able to immediately delete any "Offer" or "Need" that is reported as non-legal and flag the user who posted it.

**New:**
- Users should be able to specify if a service ("Offer" or "Need") is online or in-person.

**Change:** After providers complete a "Need", the specified number of TimeBank hours for that "Need" must be added to the provider's TimeBank balance.

**New:**
- After a task is marked as finished, both the consumer and the provider must approve its completion to trigger the time transfer.

**New:**
- The system should verify a user's account via email or phone number upon registration.

**New:**
- A user's TimeBank balance cannot exceed 10 hours. (They must first spend hours by creating a "Need" in order to earn more).

**Change:** Admins should be able to see all evaluations and should be able to ban any user.

**New:**
- Admins should be able to send a formal warning to a user before enacting a ban, with a clear reason for the warning.
- Admins should be able to ban any user after a prior warning has been issued.

**New:**
- Developer must create user roles with different permission levels, starting with an "Admin" role.

**Change:** Providers should be able to label their "Offers" by selecting a semantic tag.

**New:**
- Providers should be able to select one or more existing semantic tags from a list to label their "Offers".
- Consumers should be able to select one or more existing semantic tags from a list to label their "Needs".
- The system should allow logged-in users (Providers & Consumers) to search or filter the list of existing tags by typing.
- Logged-in Users (Providers & Consumers) should be able to create and add a new semantic tag if it does not already exist in the list.

**New:**
- The consumer/provider should be able to add descriptive tags about the exchange (e.g., "perfect timing", "great communication", "not as described"), after a task is completed.

### Requirements after negotiation
1. User Management & Authentication
- Neighbors should be able to register for a new account using a unique username, email, phone number and password.
- The system should verify a neighbor's account via email or phone number upon registration.
- Users should have one time unit when they register.
- A registered user should be able to log in to the system using their username and password.
- Users should be able to update their profile.
- Users should be able to upload optional documents to their profile for security or verification purposes.
- Users should be able to report another user or a specific "Offer"/"Need" for violating community guidelines.
- Developer must build a system where users can sign up.
- Developer must create user roles with different permission levels, starting with an Admin role, and ensure the admin panel interface changes based on these roles.
- Developer must protect private user data and passwords.

2. The Service Map (Offers and Needs)
- Neighbors and users should be able to search "Offers" and "Needs" by filtering with tags, dates, days, and values in hours.
- Neighbors and users should be able to see "Offers" and "Needs" on a map centered on their neighborhood by default.
- Neighbors and users should be able to change the search range of the map. (Ambiguity)
- Providers should be able to create, update, and delete their "Offers".
- Providers should be able to set an expiration date for their "Offers".
- Users should be able to specify whether a service ("Offer" or "Need") is online or in-person.
- Providers should be able to set their "Offers" to Available/Unavailable to temporarily pause incoming requests.
- Providers should be able to view "Needs" and submit an application to fulfill them.
- Consumers should be able to review applications from providers for their "Needs" and select one to initiate an exchange.
- When a provider accepts a "Need", the system should automatically facilitate a private messaging channel between the provider and consumer to coordinate details (location, timing, who brings required materials, etc.).
- When a consumer accepts an "Offer", the system should automatically facilitate a private messaging channel between the provider and consumer to coordinate details (location, timing, who brings required materials, etc.).
- Providers should approve consumers for their "Offers".
- Providers should be able to evaluate the consumer after completing their "Need".
- Consumers should be able to evaluate the provider after their "Need" is completed.
- After providers complete a "Need", they should fill out a survey about the difficulty level, relevance to the original "Need," and the accuracy of its estimated time.
- If a consumer rejects requests from a certain number of providers in a row, the "Need" will be deleted and the consumer will be banned for a short period of time. (Ambiguity)
- All "Offers" and "Needs" must have a minimum value of one hour.
- Developer must build a system where users can create "Offers" and "Needs", and find each other using the map and filters.
3. Semantic Tags
- Admins should be able to add, edit, and delete semantic tags, and view suggested tags from users.
- Users should be able to tag forum posts with the platform’s existing semantic tags.
- Providers should be able to select one or more existing semantic tags from a list to label their "Offers".
- Consumers should be able to select one or more existing semantic tags from a list to label their "Needs".
- Users should be able to search or filter the tag list by typing.
- Users should be able to create and add a new semantic tag if it does not already exist in the list.
- After a task is completed, both the consumer and provider should be able to add descriptive tags about the exchange (e.g., “perfect timing,” “great communication,” “not as described”).
4. TimeBank Currency
- Users should be able to see their current TimeBank balance (hours earned and available) in their profile and dashboard.
- When a consumer creates a "Need," the specified TimeBank hours must be temporarily reserved (locked).
- Consumers must define the latest date of a "Need"; after that date, reserved hours must be unlocked and the "Need" becomes passive (expired).
- Consumers should receive a notification and must confirm the completion of a "Need" before hours are transferred.
- After a task is marked as finished, both consumer and provider must approve its completion to trigger the time transfer.
- After completion and approval, the specified number of TimeBank hours must be added to the provider’s balance.
- A user's TimeBank balance cannot exceed 10 hours. (They must first spend hours by creating a "Need" to earn more)
- Developer must ensure the TimeBank system securely tracks, reserves, and transfers hours for exchanges.
- The number of people involved in a task does not affect the amount of hours exchanged.
5. Community Forums
- Admins should be able to create categories and sub-forums.
- Users should be able to create discussion threads and reply to existing threads.
- Users should be able to upload images and videos from their computer or cloud storage.
- Users should be able to link directly to an "Offer" or "Need" from the Service Map within a forum post.
- Users should be able to search threads and posts by keyword, author, or tag.
- Users should have a personal activity feed showing posts from threads they participate in or forums they follow.
- Neighbors and Users should be able to view a global list of the most recently active threads.
- Users should be able to edit or delete their own posts and comments within a reasonable time limit. (Ambiguity)
- Users must be able to report a post or comment to moderators for violations.
6. Admin & Moderation Dashboard
- Admins should be able to view lists of all users, consumers, and providers.
- Admins should be able to view all (active and passive) "Offers" and "Needs".
- Admins should be able to deactivate "Offers" or "Needs" with a statement to the user.
- Admins should be able to send a formal warning to a user before enacting a ban, with a clear reason.
- Admins should be able to ban any user after a prior warning has been issued.
- Admins should be able to immediately delete any "Offer" or "Need" reported as non-legal and flag the user who posted it.
- Admins should be able to view all evaluations.
- Admins should be able to see a dashboard of platform metrics, including: Total active exchanges, Ratio of "Offers" to "Needs", Average TimeBank balance, Reports of violations
- Admins should be able to see a list of reported contents.

7. Development Requirements
During Sub-System Development
- Developer must ensure all data is saved and retrieved correctly without loss or corruption.
- Developer must test core operations thoroughly.
- Developer should design the code to allow future features without complete rebuilds.

After Sub-System Development
- Developer should add extra features only after the main system is perfectly functional. (Ambiguity) 
> Don't ADD something ginormous to the project (the project will not be finished)

### Prioritize with MoSCoW Method
<img width="740" height="450" alt="image" src="https://github.com/user-attachments/assets/842b19b3-8691-42d9-9a40-f073f2262bb9" />

#### 1) Must Have
User Management & Authentication
- Neighbors should be able to register for a new account using an email and password.
> A unique username and phone number are "could have".
- The system should verify a neighbor's account via email upon registration. 
> Changed the requirement a little bit since phone number verification is not must have for the system. (Phone number is could have)
- Users should have one time unit when they register.
- A registered user should be able to log in to the system using their email and password.
> At first it should be email. (Username is could have)
- Developer must build a system where users can sign up.
- Developer must create user roles with different permission levels, starting with an Admin role, and ensure the admin panel interface changes based on these roles.
- Developer must protect private user data and passwords.

The Service Map (Offers and Needs)
- Neighbors and users should be able to search "Offers" and "Needs" by filtering with tags, dates, days, and values in hours.
- Neighbors and users should be able to see "Offers" and "Needs" on a map centered on their neighborhood by default.
- Providers should be able to create, update, and delete their "Offers".
- Providers should be able to set an expiration date for their "Offers".
- Users should be able to specify whether a service ("Offer" or "Need") is online or in-person.
- Providers should be able to view "Needs" and submit an application to fulfill them.
- Consumers should be able to review applications from providers for their "Needs" and select one to initiate an exchange.
- When a provider accepts a "Need", the system should automatically facilitate a private messaging channel between the provider and consumer to coordinate details (location, timing, who brings required materials, etc.).
- When a consumer accepts an "Offer", the system should automatically facilitate a private messaging channel between the provider and consumer to coordinate details (location, timing, who brings required materials, etc.).
- Providers should approve consumers for their "Offers".
- Providers should be able to evaluate the consumer after completing their "Need".
- Consumers should be able to evaluate the provider after their "Need" is completed.
- After providers complete a "Need", they should fill out a survey about the difficulty level, relevance to the original "Need," and the accuracy of its estimated time.
- All "Offers" and "Needs" must have a minimum value of one hour.
- Developer must build a system where users can create "Offers" and "Needs", and find each other using the map and filters.

Semantic Tags
- Admins should be able to add, edit, and delete semantic tags, and view suggested tags from users.
- Providers should be able to select one or more existing semantic tags from a list to label their "Offers".
- Consumers should be able to select one or more existing semantic tags from a list to label their "Needs".
- Users should be able to search or filter the tag list by typing.
- Users should be able to create and add a new semantic tag if it does not already exist in the list.

TimeBank Currency
- Users should be able to see their current TimeBank balance (hours earned and available) in their profile and dashboard.
- When a consumer creates a "Need," the specified TimeBank hours must be temporarily reserved (locked).
- Consumers must define the latest date of a "Need"; after that date, reserved hours must be unlocked and the "Need" becomes passive (expired).
- Consumers should receive a notification and must confirm the completion of a "Need" before hours are transferred.
- After a task is marked as finished, provider must approve its completion to trigger the time transfer.
- After completion and approval, the specified number of TimeBank hours must be added to the provider’s balance.
- A user's TimeBank balance cannot exceed 10 hours. (They must first spend hours by creating a "Need" to earn more)
- Developer must ensure the TimeBank system securely tracks, reserves, and transfers hours for exchanges.
- The number of people involved in a task does not affect the amount of hours exchanged.

Community Forums
- Neighbors and Users should be able to view a global list of the most recently active threads.

Admin & Moderation Dashboard
- Admins should be able to view lists of all users, consumers, and providers.
- Admins should be able to view all (active and passive) "Offers" and "Needs".
- Admins should be able to deactivate "Offers" or "Needs" with a statement to the user.
- Admins should be able to send a formal warning to a user before enacting a ban, with a clear reason.
- Admins should be able to ban any user after a prior warning has been issued.
- Admins should be able to immediately delete any "Offer" or "Need" reported as non-legal and flag the user who posted it.
- Admins should be able to view all evaluations.
- Admins should be able to see a list of reported contents.

Development Requirements
- Developer must ensure all data is saved and retrieved correctly without loss or corruption.
- Developer must test core operations thoroughly.
- Developer should design the code to allow future features without complete rebuilds.

#### 2) Should Have
User Management & Authentication
- Users should be able to update their profile.
- Users should be able to report another user or a specific "Offer"/"Need" for violating community guidelines.

The Service Map (Offers and Needs)
- Neighbors and users should be able to change the search range of the map. (Ambiguity)
- Providers should be able to set their "Offers" to Available/Unavailable to temporarily pause incoming requests.

Semantic Tags
- Users should be able to tag forum posts with the platform’s existing semantic tags.
- After a task is completed, both the consumer and provider should be able to add descriptive tags about the exchange (e.g., “perfect timing,” “great communication,” “not as described”).

Community Forums
- Admins should be able to create categories and sub-forums.
- Users should be able to create discussion threads and reply to existing threads.
- Users should have a personal activity feed showing posts from threads they participate in or forums they follow.
- Users must be able to report a post or comment to moderators for violations.

Admin & Moderation Dashboard
- Admins should be able to see a dashboard of platform metrics, including: Total active exchanges, Ratio of "Offers" to "Needs", Average TimeBank balance, Reports of violations

#### 3) Could Have
User Management & Authentication
- Neighbors should be able to register for a new account using a unique username, email, phone number and password.
- The system should verify a neighbor's account via email and phone number upon registration.
- A registered user should be able to log in to the system using their email, phone number or username and password.
- Users should be able to upload optional documents to their profile for security or verification purposes.

The Service Map (Offers and Needs)
- If a consumer rejects requests from a certain number of providers in a row, the "Need" will be deleted and the consumer will be banned for a short period of time. (Ambiguity)

Community Forums
- Users should be able to upload images and videos from their computer or cloud storage.
- Users should be able to link directly to an "Offer" or "Need" from the Service Map within a forum post.
- Users should be able to search threads and posts by keyword, author, or tag.
- Users should be able to edit or delete their own posts and comments within a reasonable time limit. (Ambiguity).
#### 4) Won't Have
- Developer should add extra features only after the main system is perfectly functional.


## 4) Requirements Specification


### Non-functional Requirements:
> - There must be a clear, step-by-step status flow for every "Need" (e.g., Open -> Provider Accepted -> In Progress -> Awaiting Consumer > Confirmation -> Completed). Both parties should be able to see the current status.
> - The system must define a clear policy for dispute resolution. For example, if a consumer refuses to confirm completion, what happens? > A rule is needed, such as: "If the consumer does not confirm or deny completion within 48 hours, the system will auto-confirm and >transfer hours, but either party can flag it for admin review afterward."

#### Functional Requirements

1) User Management & Authentication

UR-1 User Registration: 
<br>The system shall allow users to register for an account using a valid email address and a secure password.

UR-2 Email Verification: 
<br>The system shall send a verification link to the user's email upon registration, which must be clicked to activate the account.

UR-3 User Authentication: 
<br>A verified user shall be able to log in to the system using their email and password.

UR-4 User Roles & Permissions: 
<br>The system shall support distinct user roles with different permission levels, beginning with "Admin" and "User" roles. The administrative interface shall change dynamically based on the logged-in user's role.

2) Service Map ("Offer" & "Need" Management)

SM-1 Service Creation: 
<br>A logged-in user shall be able to create "Offers" (as a Provider) and "Needs" (as a Consumer).

SM-2 Service Attributes: 
<br>Each "Offer" or "Need" must include:
<br>2.1 One or more semantic tags.
<br>2.2 A value in hours (minimum 1 hour).
<br>2.3 Specification of whether the service is online or in-person.
<br>2.4 An expiration date.

SM-3 Service Lifecycle Management: 
<br>A Provider shall be able to update and delete their own "Offers." A Consumer can set an expiration date for a "Need," after which it becomes passive.

SM-4 Map View: 
<br>The system shall display "Offers" and "Needs" on a map, which defaults to centering on the user's neighborhood.

SM-5 Search and Filtering: 
<br>Users shall be able to search and filter "Offers" and "Needs" by semantic tags, dates, and value in hours.

SM-6 Provider Application: 
<br>A Provider shall be able to view "Needs" and submit an application to fulfill one.

SM-7 Application Review & Acceptance:
<br>7.1 For a "Need": The Consumer shall be able to review all applications from Providers and select one to accept.
<br>7.2 For an "Offer": The Provider shall be able to review Consumers who have accepted the offer and approve one to initiate the exchange.

SM-8 Status Flow: 
<br>Every service exchange shall follow a clear, visible step-by-step status flow ( Open -> Provider Selected -> In Progress -> Awaiting Confirmation -> Completed).

SM-9 Automated Private Messaging: 
<br>Upon mutual acceptance (Consumer selects Provider for a "Need" or Provider approves Consumer for an "Offer"), the system shall automatically create a private messaging channel between the two parties to coordinate details.

SM-10 Mutual Evaluation: 
<br>After a service is completed, the Consumer shall be able to evaluate the Provider, and the Provider shall be able to evaluate the Consumer.

SM-11 Provider Survey: 
<br>After completing a "Need," the Provider shall be prompted to fill out a survey regarding the task's difficulty, its relevance to the original description, and the accuracy of the time estimate.

3) TimeBank Currency System

TCS-1 Initial Balance: 
<br>Upon successful registration and verification, a new user's account shall be credited with one time unit (1 hour).

TCS-2 Balance Display: 
<br>Users shall be able to view their current TimeBank balance in their profile and on their main dashboard.

TCS-3 Hour Reservation: 
<br>When a Consumer creates a "Need," the specified number of hours shall be reserved (locked) from their balance. If the "Need" expires, the reserved hours shall be unlocked.

TCS-4 Balance Cap: 
<br>A user's TimeBank balance cannot exceed 10 hours. To earn more, they must first spend hours by creating and completing a "Need."

TCS-5 Completion Confirmation & Transfer:
<br>5.1 The Provider marks the service as finished.
<br>5.2 The Consumer receives a notification and must confirm completion.
<br>5.3 The Provider must also approve the completion.
<br>5.4 Upon mutual approval, the reserved hours are transferred from the Consumer's balance to the Provider's balance.

TCS-6 Transaction Invariance: 
<br>The number of people involved in a task shall not affect the amount of hours exchanged.

4) Semantic Tag System

STS-1 Tag Association: 
<br>Users shall be able to select one or more existing semantic tags from a searchable list to label their "Offers" and "Needs."

STS-2 User-Generated Tags: 
<br>If a desired tag does not exist, a user shall be able to suggest or create a new one.

STS-3 Admin Tag Management: 
<br>An Admin shall be able to add, edit, and delete semantic tags, as well as view and approve user-suggested tags.

5) Community Forums

CF-1 Active Threads View: 
<br>Users shall be able to view a global list of the most recently active threads in the community forum.

6) Administration & Moderation

AM-1 Admin Dashboard Views: 
<br>Admins shall have access to dashboards to view lists of all users, "Offers" (active and passive), "Needs" (active and passive), evaluations, and reported content.

AM-2 Content Moderation: 
<br>Admins shall be able to deactivate any "Offer" or "Need," providing a reason to the user.

AM-3 User Moderation: 
<br>3.1 Admins shall be able to issue a formal warning to a user with a clear reason. 
<br>3.2 Following a warning, an Admin can ban the user.

AM-4 Illegal Content Takedown: 
<br>Admins shall be able to immediately delete any content reported as illegal and flag the user who posted it for further review.

#### Non-Functional Requirements (NFR)

Security
<br>NFR-1.1 Data Protection: 
<br>The system must protect all private user data. Passwords must be securely hashed before being stored in the database. All sensitive data must be encrypted in transit.

NFR-1.2 Secure Transactions: 
<br>The TimeBank system must be designed to securely track, reserve, and transfer hours, preventing unauthorized manipulation or loss of balances.

Reliability
<br>NFR-2.1 Data Integrity: 
<br>All data must be saved and retrieved correctly without loss or corruption.

NFR-2.2 Testing: 
<br>All core operations and features of the system must be thoroughly tested to ensure they function as expected.

Maintainability
<br>NFR-3 Extensibility: 
<br>The system's codebase and architecture shall be designed in a modular way to allow for the addition of future features without requiring a complete rebuild.

Business Rules & Policies
<br>NFR-4 Dispute Resolution: 
<br>If a Consumer does not confirm or deny completion within 48 hours after a Provider has marked the task as complete, the system shall auto-confirm the service and transfer the hours. However, either party shall have the ability to flag the transaction for administrative review after the auto-confirmation.

***
