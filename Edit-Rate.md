## Overview

-----

This menu lets the user edit an existing SKU Rate. Only registered admin accounts have the permission to edit an SKU Rate. 

-----

STEPS

1. Click "SKUs"

2. Click "Edit" button of the selected rate

3. Edit all fields

4. Click "Update" button


-------

**Valid tests**

   1. Click the row or edit button of the selected rate. - Failed

   2. Select one existing rate then edit product

   3. Select one existing rate then edit category - Failed

   4. Select one existing rate then edit sub category

   5. Select one existing rate then edit name

   6. Select one existing rate then edit description

   7. Select one existing rate then edit SKU

   8. Select one existing rate then edit type

   9. Select one existing rate then edit charging type

   10. Select one existing rate then edit amount

   11. Select one existing rate then edit face value

   12. Select one existing rate then edit floor

   13. Select one existing rate then edit ceiling

   14. Select one existing rate then edit date effectiviry

   15. Select one existing rate then edit file



-------

**Invalid tests**

   1. Delete one rate from the list

   2. Cancel editing of one rate from the list

   3. Select one existing rate then edit product  by selecting "Product..." - Pending

   4. Edit existing product category to user typed category and not refreshing the page - Failed

   5. Sub category left as blank - Pending

   6. Remove sub category from product SMARTMONEY - Pending

   7. Remove sub category from SHOPANDSEND product - Pending

   8. Remove sub category from  LOAD product - Pending

   9. Enter sub category that is not on the dropdown list/autofill - Pending

   10. Enter sub category with alphanumeric and special character - Pending

   11. Enter single white space ONLY as sub category - Pending

   12. Remove name  from  product

   13. Replace existing name  into a  non existing or is not suggested name  on dropdown list - Pending

   14. Replace existing name  with name  that has special characters - Pending

   15. Replace existing name  with ONLY white space

   16. Select one existing rate then edit description without entering any keyword - Pending  

   17. Select one exisitng rate then edit description with whitespaces only. - Pending

   18. Select one existing rate then edit SKU without entering any keyword

   19. Select one existing rate then edit SKU with whitespaces only.

   20. Select one existing rate then edit type by selecting "Type..." - Pending

   21. Select one existing rate then edit charging type by selecting "Charging Type..." - Pending

   22. Select one existing rate then edit amount by leaving it empty

   23. Select one existing rate then edit face value by leaving it empty.

   24. Select one exisitng rate then edit floor by leaving it empty

   25. Select one existing rate then edit ceiling by leaving it empty

   26. Select one existing rate then edit file from the list - Failed
