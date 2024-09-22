## Contacts Page Authentication
Before the Contacts page (contacts.html) is presented to the user, the cookies are checked to see if any account is logged into the site. This is accomplished by a JavaScript event listener listening for the page load, and on that event it calls the `readCookie()` function. \
If the user has just logged in and was redirected to the Contacts page, a cookie with their login will have been saved and that cookie will then be accepted by the Contacts page. \
If the user tries to visit contacts.html directly without logging in first, they will only be accepted into the page if there is an existing cookie in the browser. Otherwise, they will be redirected to the login page at login.html.
###### HTML and JavaScript developed by: Max Malik

## Initial Loading of Contacts
After confirming a user is logged in, all their contacts are loaded into the contacts table by a JavaScript event listener listening for the page load, which calls the `loadAllContacts()` on that event. \
This function calls the SearchContact API on the backend with the user's userID to grab contacts specific to them, and empty strings for the Name, Phone and Email parameters to match all contacts. \
Each contact is added to the table by appending the following HTML to the table body: \
``<tr><td>${contact["Name"]}</td><td>${contact["Phone"]}</td><td>${contact["Email"]}</td></tr>`` \
where `<tr>` represents a row in the table and `<td>` represents a data cell.
###### HTML, basic CSS, and JavaScript developed by: Max Malik & Tho Pham
###### Advanced CSS developed by: TBD

## Add Contacts
A user can add a contact by pressing the "Add Contact" button. This button brings up a popup that allows the user to fill in the information required to create a contact. Upon clicking submit, the request with this information is sent to the AddContact API on the backend. \
If the contact is added successfully, it is instantly added to the table. \
If there is an error such as an invalid email, that message is sent to the user in the popup. The popup is accomplished through the `<dialog>` HTML element, and is opened and closed via the built-in JavaScript functions `openModal()` and `close()`.
###### HTML, basic CSS, and JavaScript developed by: Max Malik
###### Advanced CSS developed by: TBD

## Edit Contacts
Editing contacts is done via one of the two action buttons in a contact row. The edit buttons are dynamically generated upon the calling of `loadAllContacts()`. During this, JavaScript event listeners are added to each edit button based on their class. The event listener waits for a click of the button, and upon that click gathers the corresponding row that the button belongs to and also the contactID. The contactID is used to gather contact information (First name, Last name, Phone, Email Address). During this, a modal dialog popup is opened for the end user to edit the contact information. The fields are automatically populated with the current contact information. After this, a user can either choose to save their changes, which calls the `doEditContact()` function, or can also discard their changes by selecting the cancel button within the popup window.
###### HTML, basic CSS, and JavaScript developed by: Gabriel Hertel & Tho Pham

## Delete Contacts
Deleting contacts is done via one of the two action buttons in a contact row. The action buttons are dynamically generated upon the calling of `loadAllContacts()`. During this, JavaScript event listeners are added to each delete button based on their class. The event listener waits for a click of the button, and upon that click gathers the corresponding row that the button belongs to and also the contactID. The contactID is used to gather contact information. After gathering the contact information to be deleted, a `window.confirm()` is called to ask if the user is sure they want to delete the contact. If the user confirms that they want to delete the contact, the contact information is then passed to `doDeleteContact()` takes in the contactID and row of the contact the end user wishes to delete and then calls the the `DeleteContact.php` endpoint
###### HTML, basic CSS, and JavaScript developed by: Max Malik & Tho Pham

## Search Contacts
A user can search for a contact using the search bar. A user can type in the search criteria then click search, and all contacts where at least one of its values partially matches will be populated into the table. \
To accomplish this, a request with First Name, Last Name, Phone, and Email all being the search criteria is sent to the SearchContact API on the backend. The contacts it returns override the current table on the UI. \
In addition, a tab above the table informs the user what search criteria the table is currently displaying. Pressing the X on this tab will remove the search criteria, reset the table, and hide the tab. 
###### HTML and CSS developed by: Max Malik & Tho Pham
###### JavaScript developed by: Max Malik