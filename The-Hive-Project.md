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
During the lecture (07.10.2025) we are discuss the requirements (They were the questions but I wrote the answers):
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


## 4) Requirements Specification


### Non-functional Requirements:
- There must be a clear, step-by-step status flow for every "Need" (e.g., Open -> Provider Accepted -> In Progress -> Awaiting Consumer Confirmation -> Completed). Both parties should be able to see the current status.
- The system must define a clear policy for dispute resolution. For example, if a consumer refuses to confirm completion, what happens? A rule is needed, such as: "If the consumer does not confirm or deny completion within 48 hours, the system will auto-confirm and transfer hours, but either party can flag it for admin review afterward."
***
