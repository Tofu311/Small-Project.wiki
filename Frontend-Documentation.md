# Frontend Documentation

## Login
A user can log in on the main login page at index.html by entering their username and password in the corresponding boxes, and clicking the "Log in" button. \
Upon clicking this button, the doLogin() JavaScript function is ran, which gets the username and password values by ID and sends these to the Login API on the backend. \
If the API returns no account, the user's login does not exist, so they are told such and are not redirected. \
If the API returns a valid account, the user's login is saved in cookies (valid for 20 minutes) and they are brought to the contacts page at contacts.html. \
###### HTML, basic CSS, and JavaScript developed by: Max Malik
###### Advanced CSS developed by: TBD

## Signup
A user can sign up on the signup page at signup.html by entering their first name, last name, and their desired username and password in the corresponding boxes, and clicking the "Sign up" button. \
Upon clicking this button, the doSignup() JavaScript function is ran. \
This function first checks if the user has left one of the required fields blank. If so, they are prompted to complete the form and the function is exited. \
If everything looks good, the information is sent to the RegisterUser API on the backend. \
If the API response says the username is taken, the user is told to try a different username. \
If the username is not taken, an account is created for them in the MySQL database and the doLogin() function is called (see Login above). It will log them in with the username and password their account was just created with.
###### HTML, basic CSS, and JavaScript developed by: Max Malik
###### Advanced CSS developed by: TBD

## Switching between login and signup pages
If a user is on the login page but does not have an account, they are able to sign up for an account by clicking the "Sign up" prompt which will redirect them to the signup page. \
Likewise, if a user is on the signup page but would like to sign in with an existing account, they are able to log into their account by clicking the "Log in" prompt which will redirect them to the login page. \
Users are able to switch between the two pages seamlessly.
###### HTML, basic CSS, and JavaScript developed by: Max Malik
###### Advanced CSS developed by: TBD

## Show/Hide Password
On both the login and signup page, the password being entered is hidden by default. \
To show the password, the user can click the "Show password" button next to the password field. \
Clicking this button will reveal the password and change the "Show password" text to "Hide password". \
Clicking this new text will revert these changes. \
In code, this functionality is accomplished by using a JavaScript event listener on the button.
###### HTML and basic CSS developed by: Max Malik
###### JavaScript developed by: Tho Pham
###### Advanced CSS developed by: TBD