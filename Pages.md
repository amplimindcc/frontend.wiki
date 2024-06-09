# App
`./src/App.tsx`

The App.tsx file serves as the main entry point for the application. It sets up the necessary providers and routes for the application, ensuring that different components are rendered based on the current URL path. It ensures that users and admins can navigate to different parts of the application securely and that the application is properly localized and authenticated.

Informations regarding [Wrappers](https://github.com/amplimindcc/frontend/wiki/Components#wrappers), [Providers](https://github.com/amplimindcc/frontend/wiki/Components#providers) and [Toast](https://github.com/amplimindcc/frontend/wiki/Services#toast).

_Questions regarding App component: [@cwsyth](https://github.com/cwsyth), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# Login
`./src/pages/Login`

### Context Management
The useAuthenticatedContext hook is utilized to manage the authentication state across the application. This context provides two values:
* authenticated: Indicates if a user is currently authenticated. It is used for role based routing in the following section.
* setAuthenticated: A function to update the authenticated state.

### Role-Based Routing
Upon component mount, the useEffect hook triggers an asynchronous route, which uses `serviceHelper.routeBasedOnRole` to navigate the user to different routes based on their role (if signed in else stay on the page).

### Handling Login
The handleSubmit function includes a try-catch block to handle login attempts and displays the result inside the `Toaster`. The response status codes are managed as follows:
* **StatusCodes.OK**: Successful login and navigates to role-based routes
* **StatusCodes.FORBIDDEN**: Displays an error toast indicating invalid email or password
* **StatusCodes.TOO_MANY_REQUESTS**: Displays an error toast indicating too many login attempts
* **Default**: Handles other status codes with a generic error message
* **Catch Block**: For Network errors 

_Questions regarding Login page: [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

# ProjectStart
`./src/pages/ProjectStart`

### Submission Status
Upon component mount, the useEffect hook triggers an asynchronous fetch for the submission status of the project. This status determines whether the project has expired, started, or is still in progress:
* **expired && !isStarted**: Stay on page and render welcome container
* **expired**: Display expired container
* **isStarted**: Route to commit page 

_Questions regarding ProjectStart page: [@cwsyth](https://github.com/cwsyth), [@samuelhertrich](https://github.com/samuelhertrich)_

<br/><br/>

# Admin
`./src/pages/Admin`

## Welcome

_Questions regarding Welcome page: [@samuelhertrich](https://github.com/samuelhertrich), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## Users
`./src/pages/Admin/components/Users`
The Users page displays the user management. It shows all existing users with their respective email address, status, admin status and their invite token expiration date in a AG Grid table and offers the functionality to reinvite users, delete them or add new users.

### Adding users
Adding a new user is achieved using the **_Add User_ form**. The new users email address in the input field is checked for validity using `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` and an [Error](https://github.com/amplimindcc/frontend/wiki/Components#Error) is displayed if the email is invalid. The admin checkbox is used to specify if the new user should be a contestant or an admin. Clicking the **Add User** button asks for confirmation and sends a request to the backend. As soon as the backend returns a success the new user received an email containing his personal invite link and is rendered in the table.

### Deleting users
Deleting a user with the **Delete** button requests the backend to delete the user after confirming the action(ConfirmationModal). When the backend returns success, the table is updated and the entry for the deleted user is no longer displayed.

### Reinviting users
A custom cell renderer for a **Reinvite** button is conditionally rendered when `canBeReinvited` from the API is true for the user. Clicking this button sends a new invitation email to the corresponding users email address.

### ConfirmationModal
`./src/pages/Admin/components/ConfirmationModal`
The ConfirmationModal is shown whenever a user is added, deleted or reinvited. It features a close button, a message text and yes and no buttons. The message text is assembled based on the users email address, his admin status and the action performed on the user.

_Questions regarding User page: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## Challenges
`./src/pages/Admin/components/Challenges`

_Questions regarding Challenges page: [@Edgarianom1212](https://github.com/Edgarianom1212)_

<br/><br/>

## Submissions
`./src/pages/Admin/components/Submissions`

_Questions regarding Submissions page: [@Edgarianom1212](https://github.com/Edgarianom1212)_

<br/><br/>

# Commit
`./src/pages/Commit`

_Questions regarding Commit page: [@ImpyKid](https://github.com/ImpyKid)_

<br/><br/>

# Invite
`./src/pages/Invite`

_Questions regarding Invite page: [@cwsyth](https://github.com/cwsyth), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# Logout
`./src/pages/Logout`

This page is reached by clicking ones username in the [Navigation](https://github.com/amplimindcc/frontend/wiki/Components#navigation) component. It provides a single **Logout** button that is used to end the current session by using SpringBoots default logout endpoint.

_Questions regarding Logout page: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# ProjectState
`./src/pages/ProjectState`

This page is displayed after the user has submitted his challenge. If the user is still in `INIT` or `IN_IMPLEMENTATION` state he will be redirected to the according pages. Otherwise he will be shown a message that his Project is in review or has been reviewed. If theres a linter result available, he will be shown a collapsible (`<summary`) with his linting result. This uses the `<code>` tag to use the Browsers default monospace font and the `<pre>` tag to display the linters result string from the backend with the correct formatting.

_Questions regarding ProjectState page: [@samuelhertrich](https://github.com/samuelhertrich), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# ResetPassword
`./src/pages/ResetPassword`

_Questions regarding ResetPassword page: [@ImpyKid](https://github.com/ImpyKid), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# ResetPasswordRequest
`./src/pages/ResetPasswordRequest`

_Questions regarding ResetPasswordRequest page: [@ImpyKid](https://github.com/ImpyKid)_

<br/><br/>