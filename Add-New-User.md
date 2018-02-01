## Overview

------

This menu lets the user to add a new user to the list of registered users. Added users belong to two type of accounts; user account and admin account.

------

**Steps:**
  1. Click "Users"
  2. Enter Name
  3. Enter E-mail
  4. Enter Password
  5. Select Type
  6. Click "Save" button

------

 **Valid Parameters**

     1. Add new user (type: admin)
     2. Add new user with the maximum length of name (max length:255)
     3. Add new user (type: user)
     4. Add new user with the maximum length of name and leave distributor(user) field empty.
     5. Add new user with existing name
     6. User entered special characters only on name field
     7. Add new user with whitespace only on "user" field

 **Invalid Parameters**

     1. Add new user with empty fields
     2. Add new user with empty name
     3. User entered whitespaces only on name field
     4. Add new user over the maximum length(255) of name field 
     5. Add new user with empty email
     6. Add new user with special characters on email field
     7. User entered whitespace only on email field
     8. User entered invalid format of email
     9. Add new user with existing email
    10. Add new user using the email of the deleted user
    11. Add new user with empty password
    12. Add new user with less than 8 characters password
    13. Add new user with whitespaces only on password field
    14. Add new user without selecting "Type"
    15. Add new user with non existing email of distributor
    16. Add new user without clicking the suggested email of distributor
   
------