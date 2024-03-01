# Functional Requirements

## 1. User Registration and Authentication
- **1.1** The system shall allow users to register accounts with passwords and unique usernames.

## 2. Posting and Commenting
- **2.1** As long as it is permitted by the moderators of the community, a user shall be able to create new posts within the community.
- **2.2** Users shall have the ability to comment on posts.

## 3. Voting and Ranking
- **3.1** Users shall be able to upvote or downvote posts and comments to indicate their preferences.
- **3.2** The system shall calculate and display scores for posts and comments based on the number of upvotes and downvotes received.

## 4. Content Moderation
- **4.1** Moderators shall have the ability to ban users from the community and remove posts and comments that violate community guidelines or terms of service.
- **4.2** Moderators shall have the ability to define custom post formats.
- **4.3** The system shall support post formats to include texts, images, videos, and geolocation.

## 5. Community Creation and Management
- **5.1** Users shall be able to create new communities based on specific topics or interests.
- **5.2** A User will be assigned as the owner of the community they created.
- **5.3** Community owners shall have administrative privileges to manage community settings, rules, and moderators.

## 6. User Profile and Privacy
- **6.1** Each user shall have a profile page displaying their posts and their own bio written by themselves.
- **6.2** Users shall be able to follow other users which will show the followed user's posts in the feed of the following user.
- **6.3** Users shall be able to block other users which will make the posts of both users not available to each other.

## 7. Search and Discovery
- **7.1** Users shall be able to search for communities and users within the system.

# Non-Functional Requirements

## 1. Performance
- **1.1** The system shall be able to handle concurrent user interactions.
- **1.2** Response times for key actions such as posting, commenting, and voting shall be under 3 seconds.

## 2. Security
- **2.1** User passwords shall be hashed and stored to protect against unauthorized access.

## 3. Scalability
- **3.1** The architecture of the system shall be designed for scalability, allowing for horizontal scaling and distribution across multiple servers if necessary.

## 4. Availability
- **4.1** The system shall notify users when there will be downtime.

## 5. Usability
- **5.1** The user interface shall be intuitive and user-friendly, with clear navigation and consistent design patterns.

## 6. Data Integrity and Backup
- **6.1** The system shall implement regular backups of user data and content to prevent data loss in case of system failure or corruption.

## 7. Compliance and Legal
- **7.1** The system shall comply with relevant laws and regulations related to user data privacy.
- **7.2** Moderators shall check for intellectual property rights when necessary.
- **7.3** Terms of service and community guidelines shall be clearly communicated to users, and enforcement actions shall be consistent and transparent.
