## User management
The user management concerns users who wish to register an account with Sakura.
This constitutes client-side validation of data, and server-side registration and authentication of user credentials.
### Client side operations
The client-side validation of user data is done by making use of two forms combined in a single modal window.
The two forms are used for **User account registration** and **User login authentication** and are invoked by clicking on the _Sign In_ Link on the top right side of the home page.

IMAGE

#### User account registration
The _New Account_ form as shown below validates each field entry with respect to the semantics of the field.
For instance, an email field allows only legal email formats and the password is not validated if its not confirmed with the same value.

IMAGE

We show two instances of the form below each with invalid data and with valid data.

IMAGE
IMAGE

We make use of parsley.js library (MIT License) and use functionalities provided to validate user data.

(A work flow diagram to the server-side is to be shown)

#### User login authetication
The _Sign In_ form as shown below validates the field entries and allows user login only after successful authentication of the user credentials from the server-side.

IMAGE

(to be updated)
### Server side operations
(to be updated)