# Log In

POST to the /auth/login endpoint with form data.

The following fields are required:
* username
* password

Upon a successful login the user will be set for this session, allowing any other calls that require identification.