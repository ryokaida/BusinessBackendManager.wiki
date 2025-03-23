**ALERT: The below info is a bit outdated!**
<br /><br />

This page describes the Component Design in more detail.

# Product Management Component
This component receives input from the business owner.  Then, it adds the new product to Products table.  After the product is added, the component pushes the product to the Advertising_Queue and Selling_Queue tables (using using imported functions/API from the advertising and online store components).

## Functions
These are accessible to the business owner.
- addProduct
- getProduct - *will get the entire product, including its price*
- updateDescription
- updateTags
- updateQty
- updatePrice

## Products Table
Shown as "keyName", "dataType"<br />
```
{
    "name": "string",
    "description": "string",
    "tags": "string[]",
    "dateAdded": "date (UTC)",
    "price": "double",
    "qtyInStock": "integer",
    "linkToPhotoInS3Bucket": "string"
}
```

# Automated Advertising Component
This component receives products to advertise from the Advertising_Queue table.  Then, it uses API to post products to social media.  This component determines the correct sub-component being used based on the "platform" value in the Advertising_Queue table (e.g.: sub-component to post Instagram).  When posting, the component retrieves the necessary information and photo from th - *te pertinent product (information is either included in the queue as an object or retrieved from the database).  Next, it uses API to post the product to social media.  These posts can also be set to occur on certain dates.

## Functions
These are not accessible to the app users.
- addProductToAdvertise
- getProductToAdvertise
- postToSocialMedia

## advertising_queueitems Table
Shown as "keyName", "dataType"<br />
NOTE: The “completed” value is set to FALSE until the product is posted to social media.  Then, it is set to TRUE.<br />
```
{
    "platform": "string",
    "product": "object/string",
    "publishDate": "date (UTC)",
    "completed": "boolean"
}
```

# Automated Online Store Management Component
This component receives input from the Selling_Queue table, and it determines the correct action to take: add the product or update product.  It takes those actions using API.  Using webhooks, this component can also keep track of when items are sold in the online store.  When items are sold, this component pushes the product and its sale information (either from the product being included in queue as an object or from being retrieved from the database) to the shipping queue (using imported functions/API from the shipping tasks component).  

## Functions
These are not accessible to the app users.
- addProductToSell
- addProductToStore
- updateProductInStore
- updateQtyInStore

## selling_queueitems Table
Shown as "keyName", "dataType"<br />
NOTE: Both the “listed” and “sold” values are initially set to FALSE, and the “sellDate” value is null.  Once the product is added to the online store, “listed” is set to TRUE.  When, the product is sold, “sold” is set to TRUE, and “sellDate” is populated with the current date.<br />
```
{
    "product": "object/string",
    "listed": "boolean",
    "listDate": "date (UTC)",
    "sold": "boolean",
    "sellDate": "date"
}
```

# Shipping Task Management Component
This component receives input from the Shipping_Queue table.  his component displays tasks received on a Trello-like webpage, where the employees can complete their tasks.  This would follow a similar methodology that a YouTuber, LaurenZside (2025), has shared, , as well as a setup that I have seen at my workplace.  Once employees finish a task, the software it updates the quantity of the product in the Product table (using imported functions/API from the product management component).  Completion of tasks also results in the software notifying the business owner of the completion by pushing the notification to the Notifications table (using imported functions/API from the administration component).  Each employee has a login to access their tasks (and only their own tasks).

## Functions
These are accessible to the employees.
- viewTasks
- completeTask

## shipping_queueitems Table
Shown as "keyName", "dataType"<br />
NOTE: The “completed” value is set to FALSE until the task is completed.  Then, it is set to TRUE.<br />
```
{
    "product": "object/string",
    "employee": "string",
    "dueDate": "date (UTC)",
    "completed": "boolean"
}
```

# Administration Component
The administration component enables the business owner to add employees, remove employees, and receive notifications for completed tasks.  Editing and removing employees is done via a webpage, where they can either enter in the information to update an employee or remove an employee (using imported functions/API from the login component).  The setup would be similar to how people can add and remove people from Outlook Contact Groups in Microsoft Outlook (Microsoft, 2025).  Adding employees is done via the Notifications page, where they will be able to click a button on the notification to add the employee.  This would be similar to a set up I have seen at my workplace.  They can also mange add, update, and remove roles.  The Roles table is used in conjunction with the Users table to ensure that app users have their permissions when using the app.  This role management system would be similar to how roles can be managed in UiPath Orchestrator (UiPath, 2023).  The Notifications page will also inform business owners about completed tasks.  This will be displayed in a table sorted oldest to newest.  This would be similar to a setup I saw at my workplace.  The business owner can also remove notifications after they have read them.

## Functions
Most of these are accessible to the business owner.
- displayNotification - *(not accessible by the app users)*
- removeNotification
- addRole
- updateRole
- removeRole

## Notifications Table
Shown as "keyName", "dataType"<br />
```
{
    "employee": "name",
    "product": "string",
    "completionDate": "date (UTC)"
}
```

## Roles Table
Shown as "keyName", "dataType"<br />
```
{
    "name": "string",
    "pagesAllowed": "string[]",
    "functionsAllowed": "string[]"
}
```

# Login Component
This component enables the app users to log in and have their permissions when using the app.  When users sign in for the first time using Google OAuth, they will be added to the Users table with no roles.  They will need to be added as an employee by the business owner, and this request is pushed to the Notifications table (using imported functions/API from the administration component).  Adding users as employees sets their role to **employee**.  Upon logging in, users are redirected to the correct landing page based on their role.  The business owners are redirected to their admin page, employees are redirected to their tasks page.  If the user has no roles, they are redirected to an error page.  The users are also able to logout.

## Functions
- login - *accessible to all users*
- logout - *accessible to all users*
- addEmployee - *only accessible to the business owner*
- removeEmployee - *only accessible to the business owner*
- updateEmployee - *only accessible to the business owner*

## Users Table
Shown as "keyName", "dataType"
```
{
    "id": "integer"
    "email": "string",
    "name": "string",
    "roles": "string[]"
}
```