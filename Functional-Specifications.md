# Introduction
## Project Overview
StudArt is a website where less experienced artists can receive feedback on their artwork, and improve their performance.

## PROBLEM STATEMENT
The purpose of this project is to provide a platform where users can freely interact with each other, share their works, and build up a portfolio.

## DEPENDENCIES/ EXTERNAL SYSTEMS
* Django
* pytz
* Pillow
* React
* React-bootstrap
## DEFINITIONS AND ACRONYMS

## GOALS


# System Functions
|**Ref#**|**Functions**|**Category**|**Attribute**|**Details & Boundary Constraints**|
|-|-|-|-|-|
|1.1|Register an account|Evident|||
|1.2|Change password|Evident|||
|1.3|Add description to users account|Evident|||
|1.4|View list of tags user is subscribed to|Evident|||
|1.5|View list of users user is subscribed to|Evident|||
|1.6|Verify email adress|Hidden|||
|1.7|Validate password restrictions|Hidden|||
|2.1|Upload media file|Evident|||
|2.2|Add description to mediafile|Evident|||
|2.3|Add comment|Evident|||
|2.4|Rate mediafile of another user|Evident|||
|2.5|Rate comment of another user|Evident|||
|2.6|Add tags to mediafile|Evident|||
|3.1|Browse main page|Evident|||
|3.2|Browse available tags|Evident|||
|3.3|Browse post history of another user|Evident|||
|3.4|Subscribe to selected tag|Evident|||
|3.5|Subscribe to selected user|Evident|||
|3.6|Unsubscribe from selected tag|Evident|||
|3.7|Unsubscribe from selected user|Evident|||
||||||

# System architecture

# Entity-relationship
![Diagram](https://i.imgur.com/AboP6TM.png)

# Use Case Model
## List of actors
* Admin
* Registered user
* Unregistered user
## List of Use cases
* Register account
* Add description
* Change password
* Sign in
* Suspend account
* View subscriptions
* Create a new post
* Add tags to post
* Add a description to a post
* Add media file(s) to a post
* Add comment to another user's post
* Edit comment
* Remove comment
* Edit description
* Browse subscription feed
* Browse popular tags
* Subscribe to a tag
* Unsubscribe from a tag
* Subscribe to a user
* Unsubscribe from a user
* View a user's post history
## Use Case Diagram
![Diagram](https://i.imgur.com/Z4UTKps.png)
## System Sequence Diagrams
![Diagram](https://i.imgur.com/qxHGlKr.png)
## User Interface
![Main page](https://i.imgur.com/ZBGrjPE.png)
![User's page](https://i.imgur.com/24qMYT1.png)
![Opened post](https://i.imgur.com/9zVtvMC.png)
# Conceptual Model
### Revision Chart
|**Version**	|**Primary Author**	|**Description of Version**	|**Date Completed**	|
|-	|-	|-	|-	|
|Draft	|[oshipka](https://github.com/oshipka)	|Initial draft created for review comments  	|25.10  	|
|Draft	|[YuriyLisovskiy](https://github.com/YuriyLisovskiy)	|Minor improvements  	|27.10  	|