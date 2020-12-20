## Pre-work

![CID?](https://i.imgur.com/AmOwxdW.jpg)

| **ID** | **Interaction** | **Interaction description** |
| - | - | - |
| 1 | User - SPA application | All of the user's interactions with the website. |
| 2 | Components - Services | Components use services to connect with the backend. |
| 3 | User service - Authentication app | User service connects with the authentication app to handle registration, login, and refresh token. |
| 4 | User service - Core app | User service connects with the core app to handle user interactions - subscriptions, blocks; and admin actions - bans, deletions. |
| 5 | Comment service - Artwork app (Comment module)  | Comment service uses comment module to handle comment creations, editing, or deletions. |
| 6 | Artwork service - Artwork app (Artwork module) | Artwork service uses artwork module to handle artwork creations, editing, or deletions.|
| 7 | Artwork app - Database | Artwork app connects to the database to perform artwork and comment creations, editing, or deletions, and to perform tag and image creation. |
| 8 | Core app - Database | Core app connects to the database to perform user edits. |
| 9 | Authentication app - Database | Auth app connects to the database to create a user and to perform authentication. |
| 10 | User module - Register interface | Register interface is used to create new users. |
| 11 | User module - Login interface | Login interface dispatches tokens based on login credentials. |
| 12 | User module - Refresh token interface | Refresh token interface renews tokens without credentials reentry. |

## Discover

|No|Interaction ID| Interaction Name | Failure Short Name | Failure Description | Response |
|-|-|-|-|-|-|
|1|1|User - SPA application|Latency: too slow|Due to instance scaling container is shut down when not in use.|Wait...|
|2|2|Components - Services|Incorrectness: Invalid data|User entered forbidden symbols in a tag.|User is notified and forced to enter proper data|
|3|2|Components - Services|Incorrectness: Invalid data|User didn't enter a description.|User is notified and forced to enter proper data|
|4|2|Components - Services|Incorrectness: Invalid data|User didn't upload any images.|User is notified and forced to enter proper data|
|5|4|User service - Core app|Non-existence: Resource|May fail when trying to view nonexistent user account|Show user a 404 page|
|6|6|Artwork service - Artwork app (Artwork module)|Non-existence: Resource|May fail when trying to view nonexistent artwork|Show user a 404 page|
|7|10|User module - Register interface|Incorrectness: Invalid data|User entered an invalid password, username, or e-mail.|User is notified and given another try.|
|8|11|User module - Login interface|Bad auth: Authentication|Entered incorrect credentials|Show user "Bad credentials message" and allow him to retry|
|9|12|User module - Refresh token interface|Bad auth: Authentication|If a refresh token is expired new access token cannot be obtained|User is notified that he is not logged in. |

## Rate

|№|Effects|Portion affected|Detection|Resolution|Likelihood|Risk|
|-|-|-|-|-|-|-|
|1|Minor impairment|Less than 2%|Less than 5 minutes|Less than 5 minutes|More than once a month|▓▓▓░░|
|2|No noticeable effect|More than 50%|Less than 5 minutes|Less than 5 minutes|More than once a month|▓░░░░|
|3|No noticeable effect|More than 50%|Less than 5 minutes|Less than 5 minutes|More than once a month|▓░░░░|
|4|No noticeable effect|More than 50%|Less than 5 minutes|Less than 5 minutes|More than once a month|▓░░░░|
|5|Major impairment|Less than 2%|Less than 5 minutes|Less than 5 minutes|Multiple times a year|▓▓▓▓▓|
|6|Major impairment|Less than 2%|Less than 5 minutes|Less than 5 minutes|Multiple times a year|▓▓▓▓▓|
|7|Minor impairment|More than 50%|Less than 5 minutes|Less than 5 minutes|More than once a month|▓░░░░|
|8|Minor impairment|More than 50%|Less than 5 minutes|Less than 5 minutes|More than once a month|▓░░░░|
|9|No noticeable effect|More than 50%|Less than 5 minutes|Less than 5 minutes|Multiple times a month|▓░░░░|

## Act

┻━┻︵ \(°□°)/ ︵ ┻━┻

[< Storage](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/wiki/Storage) | [Security Model >](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/wiki/Security-Model)