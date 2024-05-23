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
API mocks are located in ``./mocks/api.ts`` and served with ``./mocks/server.ts``.

### Creating new mocks
The handler in this file only supports one API response type at a time for each route. For this reason you can not register the same route twice with different responses. Example:
