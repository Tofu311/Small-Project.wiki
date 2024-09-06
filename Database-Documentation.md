In this small project, we have two data tables comprising our MySQL database.

# Users Table

The users table keeps track of all the information about our site's users. The table contains a user's first and last name, email address, login, and password. Additionally, each user has a specific user ID that is used to ensure that users only see contacts registered to their account, and not from another user's account. There is some background logic running in the front end to ensure that every registered user has a unique login and email address associated with an account.

# Contacts Table

The contacts table keeps track of all the contacts that are stored on our site. The table contains a contact's first and last name, email address, phone number, and the user ID to which the contact is registered.

###### Database created and maintained by: Tho Pham