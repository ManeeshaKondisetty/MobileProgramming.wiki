# Mobile Programming-ICP12

***

# Task:  Working with SQLite and Firebase

I have built an android application to explore about the data manipulations using CRUD operations on Firebase and SQLite.

***


# Firebase

Authentication application using Firebase.User will be given choice to either Sign Up or Sign In.

//Image1

When user clicks on Sign Up, the user will be routed to Sign up page where user details should be entered. 

//Image2

Once the user created a profile, the user will be routed to the User page.

//Image3

If user has an account already, Sign In option can be chosen. User should give the email and password to login. The details entered by the user will be checked with the data in Firebase and then the user will be either granted or declined access.

//Image 4

On the user page, Name and phone number can be entered and this data will be stored in the relative data base on Firebase. 

If user wishes to Logout, the user can click on Logout button. 

If user wishes to Delete the profile, the user can click on Delete button. Data will be deleted from the Firebase.  

//Image 5


***

# SQLite

Company Employer and Employee details applications using SQLite Database. 

Used SQLite database helper to get database instances. 

Employee and Employer details can be entered on their respective pages to save details. If the user wishes to update the details, some mandatory key fields must be entered to update any details. 

During deletion: used the helper method getReadableDatabase() to get the database and perform a deletion.

Used delete method from the database to get the database and directly passed the values to delete method to check for the 'where argument' conditions.

During update: used the helper method getWritableDatabase() to get the writable database and perform an update.

Used Content Values are used to set the values for updates. Content values can directly be passed to Update method with column names and values for the arguments.

Update functionality takes the key as first name in Employee Table and update functionality takes the key as company in Employer Table.

Showing relevant toast messages wherever needed. Example: When user tries to delete without employee last name.

