# Tools and Packages
* **[Vitest](https://vitest.dev/)**: Testing framework for Vite projects.
* **[jsdom](https://github.com/jsdom/jsdom)**: JavaScript implementation of DOM that emulates the browser environment for vitest
* **[React Testing Library](https://testing-library.com/)**: For testing React components.
* **[User Event](https://testing-library.com/docs/user-event/intro)**: Part of the React Testing Library that simulates user interaction
* **[Mock Service Worker](https://mswjs.io/)**: Mocking backend API calls

# Configuration
* **vite.config.ts**: configure Vitest
* **testSetup.ts**: global setup for tests
* **package.json**: test related scripts
* **pipeline.yml**: further information [CI pipeline](/)

# Setup
Install dependencies
```
npm run install
```

# Run Tests
```
npm run test
```

# Structure
## Test Files
Test files can be found in the corresponding folder. For example tests for the login page are located in the ``Login.test.jsx`` file under ``./src/pages/Login``.

## API Mocks
API mocks are located in ``./mocks/api.ts`` and served with ``./mocks/server.ts``. The server file ``server.ts`` is imported inside of ``testSetup.ts`` and will be execute before each complete test run (``npm run test``). Furthermore the server handlers will be reset after each single test case. This reset is useful in case of any API handler overrides inside the test cases (more about handler override below).

### Creating and Maintaining Mocks
Mocks inside ``./mocks/api.ts`` are global and will be called by default from the frontend if needed.
Global handlers only support one API response at a time. For this reason you can not register the same handler (same HTTP type and route) twice with a different responses.

Example:
``./mocks/api.ts`` contains following handler:
```javascript
http.post(`${baseURL}/v1/auth/login`, () => {
        return new HttpResponse(null, {
        status: StatusCodes.OK,
    });
})
```
We cannot define the same handler with a different response type like this:
```javascript
// will be overwritten
http.post(`${baseURL}/v1/auth/login`, () => {
        return new HttpResponse(null, {
        status: StatusCodes.OK,
    });
}),

// will overwrite
http.post(`${baseURL}/v1/auth/login`, () => {
        return new HttpResponse(null, {
        status: StatusCodes.FORBIDDEN,
    });
})
```
The second handler is identical in HTTP type and route, therefore it will override the first handler.