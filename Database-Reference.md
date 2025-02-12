## Overview
![Syncra-Schema](https://github.com/user-attachments/assets/7f4d9727-3157-4b34-949e-707b8075ac20)

## User
Models the data collected of the User as a User and Mentor of the platform
| Field                | Type      | Description |
|----------------------|----------|-------------|
| id                  | string   | Primary key to reference the specified user record |
| firstName           | string   | User's legal first name |
| lastName            | string   | User's legal last name |
| nickname            | string   | User's given last name |
| username           | string   | Unique 6-20 character credential to identify and authenticate user |
| email              | string   | Unique email and credential to identify and authenticate user |
| hashedPassword     | string   | Encrypted version of user's password. Only used to authenticate user upon login |
| birthdate          | string   | User's birthdate stored as MMDDYYYY |
| avatar             | string   | User's image stored as a URL |
| bio                | string   | 250-character max bio provided by user |
| githubUrl          | string   | The profile link of the user's GitHub |
| profession         | string   | User's current occupation |
| overallSkillLevel  | string   | User's provided confident skill level |
| userPrefsId        | string   | ID to reference User's preferences while using the app/platform |
| role               | enum     | Tracks user's role on platform ("User", "Mentor") |
| createdAt          | datetime | Server timestamp of user's account creation |
| updatedAt          | datetime | Server timestamp of user's profile changes |

## UserPrefs
Models the preferences of the provided User
| Field                    | Type      | Description |
|--------------------------|----------|-------------|
| id                       | string   | Primary key to reference the specified User Preference record |
| userId                   | string   | ID to reference the User who owns the preference record |
| networkPrefs             | string   | Array (stored as string) that holds all of user's networking preferences |
| convoPrefs               | string   | Array (stored as string) that holds all of user's conversation preferences |
| allowsLocation           | boolean  | Boolean that allows user to opt-in/out of allowing Syncra to use location |
| agreesToPrivacyPolicy    | boolean  | Boolean that allows user to accept Syncra's Privacy Policy (must be true) |
| agreesToTerms            | boolean  | Boolean that allows user to accept Syncra's Terms (must be true) |
| prefersMarketingNotifications | boolean | Boolean to opt-in/out of Syncra's marketing emails |
| showGithubUrl            | boolean  | Boolean to show/hide GitHub profile link |
| showProfile              | boolean  | Boolean to show/hide user profile |
| galleryPermissions       | boolean  | Boolean to allow/deny gallery access |
| hardwarePermissions      | boolean  | Boolean to allow/deny hardware access |
| agreesToCoppaRegulations | boolean  | Boolean to confirm agreement with COPPA regulations |

## Projects
Models the data collected of a Syncra Project
| Field         | Type      | Description |
|--------------|----------|-------------|
| id           | string   | Primary key to reference the specified Project record |
| title        | string   | 50-character max title of the project |
| description  | string   | 250-character max description of the project |
| thumbnailUrl | string   | Thumbnail image of the project |
| githubUrl    | string   | URL to the specified project |
| viewCount    | integer  | Count of how many users viewed the project |
| likesCount   | integer  | Count of likes received |
| isPublic     | boolean  | Boolean to store project visibility |
| interestsCount | integer | Count of users interested in the project |
| ownerId      | string   | ID to reference the user who created the project |
| createdAt    | datetime | Timestamp of project creation |
| updatedAt    | datetime | Timestamp of last project update |

## Ideas
Ideas are quick drafts of what a User would like to create. These can either be made public so that others can view and collaborate on them or made private to the user. They are not fully projects but can be converted to one.
| Field      | Type      | Description |
|-----------|----------|-------------|
| id        | string   | Primary key to reference idea record |
| userId    | string   | ID to reference the user who created the idea |
| title     | string   | Title/name of the idea |
| body      | string   | Detailed description of the idea |
| isPublic  | boolean  | Boolean to set visibility of the idea |
| createdAt | datetime | Timestamp of idea creation |
| updatedAt | datetime | Timestamp of last idea update |

## Connections
Connections serve as the join table to record User to User connection, whether as User-To-User, User-To-Mentor, etc.
| Field             | Type      | Description |
|------------------|----------|-------------|
| id              | string   | Primary key to reference specified connection record |
| userId          | string   | ID to reference current authenticated user |
| connectedUserId | string   | ID to reference the user or mentor being connected with |
| status         | enum     | Current status of connection ("pending", "matched", "unmatched", "rejected", "blocked") |
| type           | enum     | Type of connection ("mentor", "networking") |
| initiatedAt    | datetime | Timestamp of initial connection request |
| acceptedAt     | datetime | Timestamp of connection acceptance |
| lastInteractionAt | datetime | Timestamp of last connection interaction |

## UserProjects
Serves as the join table between a User and a Project Collaboration. While users can own their own projects, they can also be added to other projects.
| Field      | Type      | Description |
|-----------|----------|-------------|
| id        | string   | Primary key to reference the user-project relationship |
| userId    | string   | ID to reference the user |
| projectId | string   | ID to reference the project |
| role      | enum     | Role in the project ("collaborator", "viewer", "owner") |
| joinedAt  | datetime | Timestamp when the user joined the project |
| createdAt | datetime | Timestamp of record creation |
| updatedAt | datetime | Timestamp of last update |

## Comments
A user can make comments to a project that they are associated with
| Field      | Type    | Description |
|-----------|--------|-------------|
| id        | string | Primary key to reference the comment |
| userId    | string | ID of the user making the comment |
| projectId | string | ID of the project being commented on |
| body      | string | Content of the comment |
| likes     | string | Number of likes received |