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
- Users should be able to create new discussion threads within a forum category and reply to existing threads.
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

## 3) Requirements Prioritization and Negotiation


## 4) Requirements Specification


### Non-functional Requirements:
- There must be a clear, step-by-step status flow for every "Need" (e.g., Open -> Provider Accepted -> In Progress -> Awaiting Consumer Confirmation -> Completed). Both parties should be able to see the current status.
- The system must define a clear policy for dispute resolution. For example, if a consumer refuses to confirm completion, what happens? A rule is needed, such as: "If the consumer does not confirm or deny completion within 48 hours, the system will auto-confirm and transfer hours, but either party can flag it for admin review afterward."