## Overview

------

This menu lets the user add a new SKU Category. Also, allows user to add file under the new added SKU Category. Both registered admin and user can access this feature.

------

**Steps:**
   1. Click SKU Categories
   2. Input data from the Rate Categories form
   3. Click "Save" button

 When Adding with File
   1. Click SKU Categories
   2. Input data from the Rate Categories form
   3. Click "Save" button
   4. Click recent added name of rate category on the list
   5. Click "Choose File" button
   6. Click "Update" button

-------

**Valid tests**

1. Create new RAte Category without file input

2. Create new SKU Rate Category with file input using image

3. Create new  SKU Rate Category using special characters without file input

4. Create new  SKU Rate Category using special characters with file input

5. Create new  SKU Rate Category using alphanumeric without file input

6. Create new  SKU Rate Category using numeric without file input

7. Create new  SKU Rate Category with the maximum length of name. (max length: 255)

-------

**Invalid tests**

   1. create duplicate rate 

   2. Create a new SKU Rate Category using deleted rate category name

   3. Create a new SKU Rate Category with empty field

   4. Create a new SKU Rate Category using white space

   5. Create a new SKU Rate Category over maximum length (256)  of name. (max length: 255)

   6. Create new SKU Rate Category with file input  using document - Failed


