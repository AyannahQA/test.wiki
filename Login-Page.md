## OVERVIEW ##

------
   
When a user first opens the website, the initial page they'll be directed to is the login page. Here, the user will have to login between two accounts; user account and admin account. The user will have to provide the needed credentials in order to login.

------

###  Sample Accounts:

### - Admin Account

> > > username: test@test.com

> > > password: 12345678

### - User Account

> > > username: bago@qa.com

> > > password: 12345678

----------

**Steps:**
   1. Go to URL
   2. Enter username
   3. Enter Password
   4. Click "LOGIN" button

-------

**Valid tests**

1. User logs in with different case format for username and correct password.
2. User logs in (type: admin)


**Invalid tests**

1. User logs in with different case format of password
2. User logs in with incorrect username and correct password
3. User logs in with blank username and correct password
4. User logs in with correct username and incorrect password
5. User logs in with correct username and blank password
6. User logs in with blank username and password
7. Unregistered user logs in

-------