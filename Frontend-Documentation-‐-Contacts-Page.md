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