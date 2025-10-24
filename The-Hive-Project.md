Page:
[Requirements Elicitation and Analysis](#requirements-elicitation-and-analysis)
<br>1)[Requirements Discovery](#1-requirements-discovery)
<br>2)[Requirements Classification and Organization](#2-requirements-classification-and-organization)
<br>3)[Requirements Prioritization and Negotiation](#3-requirements-prioritization-and-negotiation)
<br>4)[Requirements Specification](#4-requirements-specification)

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
> Notes:
> - There must be a clear, step-by-step status flow for every "Need" (e.g., Open -> Provider Accepted -> In Progress -> Awaiting Consumer > Confirmation -> Completed). Both parties should be able to see the current status.
> - The system must define a clear policy for dispute resolution. For example, if a consumer refuses to confirm completion, what happens? > A rule is needed, such as: "If the consumer does not confirm or deny completion within 48 hours, the system will auto-confirm and >transfer hours, but either party can flag it for admin review afterward."

### Functional Requirements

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

### Non-Functional Requirements (NFR)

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

# Scenarios & Mockups

## Persona List

1) Alex Chen (The Curious Newcomer)
Alex is a 28-year-old freelance graphic designer who moved the neighborhood recently. He enjoys his work but feels disconnected from his new neighborhood. He's tech-savvy and active on local social media groups, which is where he discovered the time-banking platform. Intrigued by the idea of meeting people and trading skills without money, Alex decides to sign up. He's hoping to offer his design skills and maybe get some help assembling new furniture in return.

2) Jane Miller (The Parent & Student)
Jane Miller is a dedicated master's student and a mother to a lively 4.5-year-old daughter. With her husband working long hours, she often struggles to find a trustworthy babysitter for the evenings when her classes run late. She's hoping to find someone in her neighborhood and, in return, can offer her academic skills like proofreading or research help.

3) Austin Page (The Newcomer & Provider)
Austin Page is a college student living in a dorm, new to the city. To earn some time credits and connect with his new community, he's offering guitar lessons and help with household chores. He's a friendly and reliable individual hoping to make his new neighborhood feel more like home.

4) Elizabeth Taylor (The Senior & Community Pillar)
Elizabeth Taylor is a 70-year-old retiree who has lived in her home for over 40 years. Since her husband passed, she sometimes needs a hand with heavier chores like gardening or moving boxes. She's an avid art history enthusiast, loves talking about her grandchildren, and is eager to share her knowledge with a friendly neighbor.

5) Taylor Hope (The Energetic Teen)
Taylor Hope is an energetic 16-year-old high school student who's always on the move. When he's not playing basketball, he's looking to earn hours by running errands or making local deliveries on his bike. He's saving up his time credits to get tutoring for his upcoming math exams.

6) Elmira McArthur (The Community Guardian)
Elmira is a 45-year-old retired project manager who now runs a local community center. As one of the platform's founding members, she volunteers as an administrator because she is passionate about fostering a safe and fair environment for her neighbors. She is patient, detail-oriented, and has a strong sense of justice. Her main goal is to resolve conflicts thoughtfully to maintain trust within the community.


## Scenarios: 

### 1. Alex signs up, verifies email, and sees starting balance
- Primary persona: Alex Chen (The Curious Newcomer)
- Goal: Create an account, verify email, sign in, and confirm the initial time-credit balance is displayed.

Steps:
1. Alex opens the app and chooses "Sign up".
2. He fills in name, email, date of birth and passwords and accepts Terms and Services & Privacy Policy.
3. The system creates a provisional account and sends a verification email (UR-1, UR-2).
4. Alex clicks the verification link, which marks the email verified and activates the account (UR-2).
5. Alex signs in with his email and password (UR-3).
6. The dashboard shows a starting balance (TCS-1).

Requirement mapping: UR-1, UR-2, UR-3, TCS-1

Acceptance criteria:
- Account creation succeeds with valid input and sends a verification email.
- Clicking the verification link sets the account to active and allows authentication.
- After first login the dashboard displays the initial time-credit balance and at least one suggested item.

Edge cases:
- User provides an already-registered email (system shows a clear error and offers password reset).
- Verification link expires (system allows resending verification).
- Weak password rejected with helpful guidance.

Pages:
- [x] Homepage, 
- [x] Sign-up form/page, 
- [x] Sign-in form/page, 
- [x] User profile page / Owner

### 2. Austin posts a guitar lesson offering with tags and availability
- Primary persona: Austin Page (The Newcomer & Provider)
- Goal: Create a clear, discoverable service offering to earn time credits.

Steps:
1. Austin signs in and navigates to "Create Offer" (SM-1).
2. He enters title, description, hourly estimate, location preference (in-person/remote), and his hourly cap (SM-2).
3. He attaches tags (guitar, tutoring) and optionally creates a new tag if needed (STS-1, STS-2).
4. He sets availability windows and chooses to publish the offer (SM-3).
5. The system validates inputs, publishes the service, and shows it in the Provider's dashboard and search results.

Requirement mapping: SM-1, SM-2, SM-3, STS-1, STS-2

Acceptance criteria:
- Offer is created only with required fields and valid attributes.
- Tags are associated properly and appear in search filters.
- Offer lifecycle actions (publish, unpublish, edit, delete) are available from the dashboard.

Edge cases:
- Missing required fields prevents publish with clear errors.
- Duplicate or abusive tags are flagged for moderation.
- Provider sets availability that overlaps with an existing accepted booking (system warns of conflict).

Pages:
- [x] Create Service Page / Offer View
- [x] Services Page / Offers View

### 3. Taylor searches the map and applies for a gardening request

- Primary persona: Taylor Hope (The Energetic Teen)
- Goal: Find a nearby gardening need, filter by duration and tags, and apply.

Steps:
1. Taylor opens the "Find Needs" view and chooses Map View (SM-4).
2. He uses filters for distance (< 2 km), tags (gardening), and estimated hours (2-4) (SM-5).
3. The map updates to show matching needs; he taps a nearby request with a clear description.
4. He reviews the request and clicks "Apply" to offer help (SM-6).
5. The system records his application and notifies the consumer.

Requirement mapping: SM-4, SM-5, SM-6

Acceptance criteria:
- Map and list views reflect active filters and nearby results.
- Applying sends a notification to the requester and records the provider's interest.
- Provider's application shows in their dashboard as pending.

Edge cases:
- No matching needs in filters (system suggests relaxing filters or subscribing for alerts).
- User's location not available (fallback to manual location entry).
- Provider tries to apply to a need already assigned (application blocked and explained).

Pages:
- [x] Services Page / Needs View
- [x] Service Detail Page / Need View

### 4. Jane requests babysitting; Elizabeth is accepted and they decide where the child will stay

- Primary persona: Jane Miller (The Parent & Student) as Consumer; Elizabeth Taylor as Provider
- Goal: Consumer posts a need, reviews applicant(s), accepts a provider, completes the need, and the parties decide whether the child will stay at the consumer's home or the provider's home.

Steps:
1. Jane posts a babysitting need with date/time and required skills.
2. Elizabeth applies; Jane reviews Elizabeth's profile, past tags, and any caregiver qualifications (biography) (SM-7).
3. Jane accepts Elizabeth and the system opens a private chat thread for logistics and permissions (SM-9) and the system prompts evaluations (SM-10).
4. During the chat they explicitly agree which home the child will stay in during the session (Jane's home or Elizabeth's home), and the system records the chosen location and any special instructions or permissions.
5. Status transitions to "Scheduled" and reserved hours are held from Jane's balance (SM-8, TCS-3).
6. After the session they mark the need as complete; both confirm completion and the system transfers time credits to Elizabeth (TCS-5).

Requirement mapping: SM-7, SM-9, SM-8, TCS-5, SM-10, (TCS-3 implicitly referenced)

Acceptance criteria:
- Consumers can view applicants, accept one, and initiate a private message.
- The private chat supports recording of agreed location (home of consumer or provider) and any necessary permissions.
- Status updates follow the expected flow: Open -> Applied -> Scheduled -> In-progress -> Complete.
- Time credit reservation and transfer occur atomically on completion confirmation.
- Both parties can submit ratings; system prevents fake duplicate evaluations.

Edge cases:
- Provider cancels after acceptance (system offers rescheduling or refund path to consumer and releases reserved hours).
- Disagreement about location or permissions arises (system records pre-session agreement and offers mediation/escalation flow).
- Consumer fails to confirm completion (escalation/reminder flow to ensure fairness).

Pages:
- [x] User Profile Page / Public View
- [x] Approved Need Page (with status and messages)
- [x] Confirmation Need Form / Consumer View

### 5. Alex completes a moving-help request and checks balances and caps

- Primary persona: Alex Chen (The Curious Newcomer)
- Goal: Provide help with moving, confirm completion, see transferred time credits, and ensure balances respect caps.

Steps:
1. Alex is accepted for a moving-help need and the system reserves the agreed hours from the consumer (TCS-3).
2. He completes the job and both parties confirm completion (TCS-5).
3. System transfers hours and updates both users' balances; if Alex's new balance would exceed cap, credits are capped and overflow handled per policy (TCS-4).
4. Alex receives a short survey about consumer and the task (SM-11).
5. The updated balance is visible on Alex's profile (TCS-2).

Requirement mapping: TCS-3, TCS-5, TCS-2, TCS-4, SM-11

Acceptance criteria:
- Hour reservation prevents double-booking and shows in both user dashboards.
- Completion of mutual confirmation triggers the transfer of hours (or applies cap rules correctly).
- Balance display reflects new balance and any capped amounts with clear messaging.
- Provider receives and can submit the post-service survey.

Edge cases:
- Transfer would exceed recipient's balance cap (system credits up to cap and queues/returns remainder according to policy).
- One party disputes completion (initiates Admin moderation flow).
- Network or service failure during transfer (system retries and notifies users of transient state).

Pages:
- [x] Approved Need Status / Provider View
- [x] Confirmation Need Form / Provider View
- [x] User profile page / Owner

### 6. Elmira flags abusive content; Admin reviews and resolves

- Primary persona: Elmira McArthur (The Community Guardian) reporting; Admin persona (community moderator)
- Goal: Report content or user, have admin review, and take moderation actions if needed.

Steps:
1. Elmira flags a service listing and a message she deems abusive through the "Report" action.
2. The system creates a dispute ticket and notifies moderators (NFR-4).
3. An admin opens the admin dashboard, reviews the ticket, inspects the user history. (AM-1, AM-2).
4. Admin can take actions: warn user, temporary suspension, remove content, or escalate to full ban (AM-3).
5. Resolution is recorded, both reporter and affected user receive notifications, and any automated reversals (for time-credit transfers) are carried out if required.

Requirement mapping: NFR-4, AM-1, AM-2, AM-3

Acceptance criteria:
- Reports create auditable tickets and appear on the admin dashboard.
- Admins can view full context and execute moderation actions with confirmations.
- Users receive clear notices about outcomes and appeal instructions.

Edge cases:
- False reports (admin can mark as dismissed and optionally warn the reporter about misuse).
- Multiple simultaneous reports for the same content (system consolidates tickets for triage).
- Urgent safety issues (system supports priority routing and temporary automatic takedown while under review).

Pages:
- [x] Admin Dashboard
- [x] Admin Services View / Service View
- [x] Admin Users View / User View
- [x] Admin Reports View

## Mockups:

### Scenario 1 — New User Onboarding (Alex)
Pages to mockup:
1. Homepage / Landing (signed-out)
   - Purpose: Lead-in to sign up, show platform benefits
<img width="1326" height="755" alt="Screenshot 2025-10-24 at 14 16 00" src="https://github.com/user-attachments/assets/6321dac1-9fd4-4480-8cde-bae2d00c6251" />

2. Sign Up / Registration form
<img width="1326" height="770" alt="Screenshot 2025-10-24 at 14 16 50" src="https://github.com/user-attachments/assets/38cbef7d-2504-4daa-be53-e3b59870750d" />

3. Email verification success
<img width="495" height="770" alt="Screenshot 2025-10-24 at 14 17 21" src="https://github.com/user-attachments/assets/4519ee9c-e801-4f85-9e4d-1fc093b98876" />

4. Login Dashboard & Edit Status
   - Show profile page of the user
<img width="582" height="770" alt="Screenshot 2025-10-24 at 14 18 07" src="https://github.com/user-attachments/assets/2d00fd50-6523-4e55-92f9-4f9303dcaf0f" /

<img width="582" height="770" alt="Screenshot 2025-10-24 at 14 18 45" src="https://github.com/user-attachments/assets/183fc8ef-0525-49c4-b148-60ada1a5e163" />
>

### Scenario 2 — Creating an Offer (Austin)
Pages to mockup:
1. Create Offer (service form)
   - Fields: title, description, hours estimate, tags, availability calendar
<img width="453" height="790" alt="Screenshot 2025-10-24 at 14 20 14" src="https://github.com/user-attachments/assets/4fa2daa7-451a-4887-8847-0c4e110915cf" />

2. Offer Preview / Published Offer page
   - Show tags, visibility toggle, lifecycle controls (edit/unpublish)
<img width="885" height="777" alt="Screenshot 2025-10-24 at 14 21 05" src="https://github.com/user-attachments/assets/1b7406f0-1686-4b25-ae85-dec643cec52c" />

### Scenario 3 — Looking for a Need (Taylor)
Pages to mockup:
1. Find Needs (List view)
   - Filters visible (tags, distance, hours)
<img width="1071" height="682" alt="Screenshot 2025-10-24 at 14 25 13" src="https://github.com/user-attachments/assets/64e5e70c-fb25-48fb-9e67-62467be9fc04" />

2. Find Needs (Map view)
   - Map with pins and popovers
<img width="1071" height="682" alt="Screenshot 2025-10-24 at 14 24 49" src="https://github.com/user-attachments/assets/4c7bf6cd-39ea-4a68-824f-9e81683cf20f" />

3. Need Detail (apply flow)
   - Apply button and quick apply modal
<img width="1071" height="725" alt="Screenshot 2025-10-24 at 14 25 39" src="https://github.com/user-attachments/assets/4369da28-19c3-4693-b926-ab8726a555e0" />
<img width="1071" height="725" alt="Screenshot 2025-10-24 at 14 26 11" src="https://github.com/user-attachments/assets/8e4080ca-2150-4533-8bc4-e28fb3ffba58" />


### Scenario 4 — Handshaking / Babysitting (Jane & Elizabeth)
Pages to mockup:
1. Need Detail (consumer view with applicants & Private Chat / Logistics)
   - Show applicant cards with last messages and accept button
   - Show the conversation where they decide the location; include a small modal or field to record agreed location and permissions
<img width="817" height="671" alt="Screenshot 2025-10-24 at 14 29 08" src="https://github.com/user-attachments/assets/6f0278f7-d2f9-483e-9e2b-45b5e056e867" />

2. Application Review
   - Profile page
<img width="817" height="717" alt="Screenshot 2025-10-24 at 14 29 35" src="https://github.com/user-attachments/assets/65ee9bd8-e588-4fde-8f2d-0d3d508e1a26" />

3. Completion confirmation & evaluations
<img width="324" height="752" alt="Screenshot 2025-10-24 at 14 30 37" src="https://github.com/user-attachments/assets/c2ea1afb-e906-4e98-8a30-5ad307504e1e" />

### Scenario 5 — Accomplishment of a Need (Alex moving help)
Pages to mockup:
1. Need Detail (consumer view that accepted Alex)
<img width="818" height="680" alt="Screenshot 2025-10-24 at 14 32 22" src="https://github.com/user-attachments/assets/1d0aa398-5a20-47a8-921a-167296e4f919" />

2. Completion confirmation (Provider Survey / Ratings) & transfer modal
   - Short survey (SM-11) after completion
<img width="580" height="787" alt="Screenshot 2025-10-24 at 14 40 55" src="https://github.com/user-attachments/assets/8351ab6f-6d3e-499c-9f57-bc10a02dfc3e" />

3. Provider Dashboard
   - Show ongoing/upcoming services
<img width="872" height="787" alt="Screenshot 2025-10-24 at 14 39 47" src="https://github.com/user-attachments/assets/35977ee6-0994-48a3-a667-f1ffacd6234a" />


### Scenario 6 — Admin Moderates a Dispute (Admin Elmira)
Pages to mockup:
1. Admin Dashboard (ticket queue)
   - Purpose: Triage incoming reports with priority, reporter, and quick actions
   - Elements: filter bar (priority, status), ticket list with summary, quick action buttons, search
<img width="1419" height="784" alt="Screenshot 2025-10-24 at 14 42 41" src="https://github.com/user-attachments/assets/5ab32cb6-e2de-4355-9c82-9dfe08e246e2" />


2. Admin Reports View (consolidated reports)
   - Purpose: Show grouped/related reports and bulk actions
   - Elements: grouping by content/service, bulk-select, merge/consolidate action, tags/labels
<img width="1419" height="451" alt="Screenshot 2025-10-24 at 14 42 52" src="https://github.com/user-attachments/assets/b2ad23fb-8aae-421e-bb3c-7d2161449a96" />


3. Admin Service View (Service detail + history)
   - Purpose: Inspect a specific service listing including edits, reports, and transactions
   - Elements: service content, edit history/timeline, linked transactions, report count, action buttons (remove, flag)
<img width="1419" height="633" alt="Screenshot 2025-10-24 at 14 43 02" src="https://github.com/user-attachments/assets/42fdc796-08e8-4604-9ce7-2eff538db54b" />

4. Admin User View (User profile + moderation history)
   - Purpose: Inspect a user's account, prior reports, messages, and sanctions
   - Elements: profile summary, reputation/score, past reports, sanctions log, action buttons (warn, suspend, ban)
<img width="1419" height="633" alt="Screenshot 2025-10-24 at 14 43 12" src="https://github.com/user-attachments/assets/fb34ea09-c0ab-4a0a-ac80-45bf14a86dac" />


5. Ticket Detail / Investigation Pane
   - Purpose: Full context for a single ticket with attachments and evidence
   - Elements: message history, uploaded media, timeline of events, recommended actions, escalate button
<img width="462" height="748" alt="Screenshot 2025-10-24 at 14 43 59" src="https://github.com/user-attachments/assets/84e91aee-c595-4187-bb71-d957d30e492e" />


---