Reference: https://github.com/gcivil-nyu-org/nyc-accessible-restaurant-advisor/wiki/High-Level-Analysis

# High-Level Context Diagram

![high level diagram](https://github.com/gcivil-nyu-org/Wednesday-Fall2023-Team-1/assets/113962530/6f470cba-382c-497a-b74c-4389fb3c1adb)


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
- As a user, I want to sign up or log in to the website using my Spotify account.
- As a user, I want to create, edit, and update my account profile.

### View Dashboard - User
User can view their detailed dashboard of their current vibe. Whenever the user logs into the website dashboard be first page visible. The dashboard would include a layout enabling users to travel from different features of the platform.
- As a user, I want to get real-time updates on my vibe on my dashboard so that I can see day-to-day how my vibe is impacted by the music I hear.
- As a user, I want to see how my vibe changed over time so that I can see how my listening patterns are changing.
- As a user, I want to locate factors affecting my vibe on my dashboard, such as my listening history and top tracks so that I can see how they are contributing to my overall score.
- As a user, I want to see recommendations of songs based on my vibe so that I can expand my music taste based on what I like and listen regularly.
- As a user, I want to see the current trending vibes or tracks so that I can explore.
- As a user, I want to view upcoming music events related to my vibe near me so that I can attend if interested.

### Chatrooms - User
Users can easily join and leave any chatroom on the website. Users can report if anyone is not following the community guidelines to the admin.
- As a user, I want to easily join or leave any chat room.
- As a user, I want to be able to search for a particular chatroom.
- As a user, I want a way to report someone who is not following community guidelines or rules.
- As a user, I would love to listen to songs together with everyone in the chatroom.
- As a user, I want to view a list of chat rooms I have joined on my dashboard.

### Match with other user - User
Users can pair with users on the platform. Each user signed up using their Spotify account and can search and send friend requests to other users using their Spotify username. Users can easily remove someone from their paired user list. Users can view the profile and vibe of other users.
- As a user, I want to be able to match with other users based on my vibe and location so that I can chat, connect and interact with them.
- As a user, I want to be able to search for a particular user on the platform so that I can interact with users I already known.
- As a user, I want to view the profile of the user I am paired with so I can now if this is an user I would like to interact to.
- As a user, I want to be able to private message other users so I can chat and connect with them.
- As a user, I want to easily remove someone from my paired user list so that I can have a choice over who can connect with me.
- As a user, I want to access paired users' music so that I can explore their music taste. 
- As a user, I want to see the comparison of my vibe dashboard with the paired users so that I can see how similar we are. 
