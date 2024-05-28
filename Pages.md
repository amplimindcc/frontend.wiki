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