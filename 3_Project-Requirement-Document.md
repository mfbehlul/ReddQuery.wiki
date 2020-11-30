# 1.Introduction

TweeQuery is a web application that able to make some queries on Twitter for special keywords which is given by user.

# 2.Functional Requirements
## 2.1. Login&Sign-up Processes Management
### 2.1.1. Sign-up Process
* Visitors shall type their username, password and email to the register form in order to the sign-in to the system.
* System shall check whether the username and e-mail is exist in the database or not.
* System shall send an confirmation e-mail to the user's mail address in order to confirm mail address.

### 2.1.2. Login Process
* Users shall enter his/her username and password to the login form.
* System shall check username and password whether entered informations are correct or not.
* System shall reject the login operation if username or password is incorrect.
* System shall redirect the user to the main page if username and password is correct.

## 2.2. Content Management
### 2.2.1. Create a Query
* Users shall be able to make a query with special keywords.
* Users shall be able to choose the date range that they want.
* System shall determine the relevant keywords with the keyword that given by user.

### 2.2.2. Save the Query Results
* Users shall be allowed to save their queries if they want.

### 2.2.3. Delete the Query Results
* Users shall be allowed to delete the saved queries.

# 3.Nonfunctional Requirements
* System shall store the user information safely in order to preserve user information from the attacks.