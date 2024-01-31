# Entity Relationship Diagram
![AdSpot ER Diagram](https://github.com/SEG4900-Capstone-Group-T88/AdSpot-Marketplace/blob/main/diagrams/AdSpot%20ER%20Diagram.png)

# Relational Database Schema
USER(_email_, _userType_, password, firstName, lastName, middleInitial, streetName, streetNumber, aptNumber, city, postalCode, state)

SOCIALMEDIAACCOUNT(_handle_, _platform_, _USER-email_, _USER-userType_, numberOfFollowers)

instSocialMediaAccountTopic(_SOCIALMEDIAACCOUNT-handle_, _SOCIALMEDIAACCOUNT-platform_, _USER-email_, _USER-userType_, topic)

LISTING(_startDate_, _endDate_, _SOCIALMEDIAACCOUNT-handle_, _SOCIALMEDIAACCOUNT-platform_, _USER-email_, _USER-userType_, price, status, type)

**Primary Keys:** Italicized

**Foreign Keys:**

SOCIALMEDIAACCOUNT.USER-email to USER.email

SOCIALMEDIAACCOUNT.USER-userType to USER.userType

instSocialMediaAccountTopic.SOCIALMEDIAACCOUNT-handle to SOCIALMEDIAACCOUNT.handle

instSocialMediaAccountTopic.SOCIALMEDIAACCOUNT-platform to SOCIALMEDIAACCOUNT.platform

instSocialMediaAccountTopic.USER-email to USER.email

instSocialMediaAccountTopic.USER-userType to USER.userType

LISTING.SOCIALMEDIAACCOUNT-handle to SOCIALMEDIAACCOUNT.handle

LISTING.SOCIALMEDIAACCOUNT-platform to SOCIALMEDIAACCOUNT.platform

LISTING.USER-email to USER.email

LISTING.USER-userType to USER.userType

# Relational Model
![AdSpot Relational Diagram](https://github.com/SEG4900-Capstone-Group-T88/AdSpot-Marketplace/blob/main/diagrams/AdSpot%20Relational%20Model.png)

# Constraints
USER:
* User email must be of a valid email format
* User password length must be greater than 8
* User type will be either "CREATOR" or "ADVERTISER'
* User first name is a string, cannot be null
* User last name is a string, cannot be null
* User middle initial is a string
* User street number is an Integer, cannot be null
* User street name is a string, cannot be null
* User apartment number is an Integer
* User city is a string, cannot be null
* User postal code is a string, cannot be null
* User state is a string, cannot be null

SOCIALMEDIAACCOUNT:
* Handle is a string starting with @, cannot be null
* Platform is a string, cannot be null
* Number of followers is an integer, cannot be null

LISTING:
* Start date is a date, cannot be null
* End date is a date, cannot be null
* Price is a float, cannot be null
* Status will be either "ACTIVE", "SOLD", or "INACTIVE'"
* Type is a string, cannot be null

instSocialMediaAccountTopic:
* Topic is a string, cannot be null

# Class Diagram
![AdSpot UML Diagram](https://github.com/SEG4900-Capstone-Group-T88/AdSpot-Marketplace/blob/main/diagrams/AdSpot%20UML%20Diagram.png)