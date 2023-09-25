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
### Account Registration and Management - User 
Users can register on our website by signing in via Spotify API and connecting their profile to Spotify. They can log in to our website with the same Spotify accounts they created an account with. They can also edit their profile and add extra details.
- As a user, I want to be able to sign up to the website using my Spotify account.
- As a user, I want to be able to log into my account using my username and password.
- As a user, I want to be able to create, edit, and update my account profile.


### View Dashboard - User
User can view their detailed dashboard of their current vibe. Whenever the user logs into the website dashboard be first page visible. The dashboard would include a layout enabling users to travel from different features of the platform.
- As a User, I want to view my dashboard as soon as I log in.
- As a user, on my dashboard I want to get real-time updates on my vibe.
- As a User, I want to see recommendations of songs based on my vibe.
- As a User, I want to be able to locate the factors affecting my vibe on my dashboard. For example, listening history and top listening.
- As a User, I want easy to travel to other pages of the website from the dashboard.
- As a User, I want to view a list of chat rooms I have joined on my dashboard.
- As a User, I want to view the upcoming events near me.

### Chatrooms - User
Users can easily join and leave any chatroom on the website. Users can report if anyone is not following the community guidelines to the admin.
- As a User, I want to easily join or leave any chat room.
- As a User, I want a functionality to search for a particular chatroom.
- As a User, I want a way to report someone who is not following community guidelines or rules.
- As a User, I would love to listen to songs together with everyone in the chatroom.

### Match with other user - User
Users can paired with another user on the platform. Each user signed up using their Spotify account and can search and send friend requests to other users using their Spotify username. Users can easily remove someone from their paired user list. Users can view the profile and vibe of other users 
- As A User, I want the ability to easily get paired with new users
- As a User, want to view the profile of the user I am paired with.
- As a User I want functionality to search for a particular user on the platform.
- As a User, I want to get recommendations from new users based on my vibe and location.
- As a User, I want to easily remove someone from my paired user list.
