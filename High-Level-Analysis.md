Reference: https://github.com/gcivil-nyu-org/nyc-accessible-restaurant-advisor/wiki/High-Level-Analysis

# High-Level Context Diagram

# User Personas

## User

In our application, the users are people who share their Spotify data containing their recently played tracks and artists, and the application provides insights and evaluations of their music interests and allows connecting with other users sharing the same genre interests. Users can register on our application, allow permission to access their Spotify data and manage their personal information. Besides, users can design their profiles with a short biography of themselves, profile avatars, vibe scores, vibe tags, and achievements.

Users can view their dashboard loaded with their music interests, vibe scores for different genres throughout the day, recommended playlists/tracks according to the current vibe, and upcoming music events based on the user's vibe/favorite artists. Additionally, a user can view profiles of other users sharing the same vibe tags and interests, and on nearby locations. They can see extended vibe reports of their paired users, including vibe score comparisons, statistics, and vibe leaderboards.

Users can connect and share their thoughts, music interests, and "vibe" together with paired users. Users can send a pairing request to a user and the connection is established when the invitee user accepts the request. Paired users can exchange discussions with each other and listen together through chatrooms. Moreover, users can join in group channels to discuss topics related to music and artists. 

## Administrator

The administrator can observe and manage users within the application and ensure all interactions follow the community guidelines set by the application.

The administrator has the authority to observe the activities of users in the application within the designated location. In other words, administrators can view the username, profile avatar, biography, and other user-defined profile information to keep the platform from expressions of hate, racism, and violence. The administrators can send warnings to the violating users and can block or delete the user account if they continue to violate. 

Furthermore, administrators can review report requests by users on chat/groupchats, user activity, and behavior. Upon such requests, the administrator would acquire viewing access to the recent chat and groupchat histories and can take necessary action (temporary blocking or permanent banning) on users violating the guidelines of the application.

# Epics
## Account Registration and Management - User 
Users can register on our website by signing in via spotify API, connecting profile to spotify. They can log in to our website with the same spotify accounts they created account with. They can also edit their profile and add extra details.
 - As a user, I want to be able to sign up to the website using my spotify account .
 - As a user, I want to be able to log into my account using my username and password.
 - As a user, I want to be able to create, edit, and update my account profile.
 - As a user, I want to get realtime update on my vibe.

## View Dashboard - User
User can view their detailed dashboard of their current vibe. Whenever user login into the website dashboard would be first page visible.
 - As a user, i want to view my dashboard as soon as i login.
 - As a user, i want to be able locate the factors affecting my vibe on my dashboard. Example, listening history and top listening.
 - As a user i want easy travel to other page of website from dashboard.
 - As a User, i want to view list of chat room i have joined on my dashboard.
 - As a User, i want to view the upcoming events near me.

## Chatrooms - User
User can easily join and leave any chatroom on the website. User can report if anyone is not following the community guidelines to the admin.
 - As a User, I want to easily join or leave any chat room.
 - As a User, i want a functionality to search for particular chatroom.
 - As a User, I want a way to report someone who is not following community guidelines or rules.
 - As a User, i would love to listen to songs together with everyone in chatroom.

## Match with other user - User
User can paired with other user on the platform. Each user signed up using their spotify account, can search and sent friend request to  other users using their spotify username. User can easily remove someone from their paired user list. User can view profile and vibe of other users 
 - As A User, i want ability to easily get paired to new users
 - As a User, want to view profile of user i am paired with.
 - As a User i want functionality to search for a particular user on the platform.
 - As a User, i want to get recommendations of new user based on my vibe and location.
 - As a User, i want to easily remove someone from my paired user list.
