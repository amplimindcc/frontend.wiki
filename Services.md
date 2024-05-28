# serviceHelper
`./src/services/serviceHelper.ts`

The serviceHelper is used in order to decrease redundancy in different pages/components and augment raw requests. We do not want to interfere with the minimalist request functions in the service files themselves to guarantee maximum customization. Therefore often occurring data processing logic, error handling, toast displays etc. (redundancy) will be defined inside the `serviceHelper`.

Example `serviceHelper.checkAdmin()`:
```javascript
const checkAdmin = async () => {
    try {
        const res = await user.checkAdmin(); // import and use user service function

        if (res.ok) {
            const { isAdmin } = await res.json(); // process data
            return isAdmin; // change return type
        }
    } catch (err) { // error handling
        toast.showToast(ToastType.ERROR, 'Connection error. Try again later.'); // display toast
    }

    return null; // change return type
};
```
In this case we augmented the `user.checkAdmin()` function by error handling with a `Toast` and extracting the needed response object in order to directly return it.

_Questions regarding serviceHelper: _[@cwsyth](https://github.com/cwsyth)_

<br/><br/>

# Toast
`./src/services/toast.ts`

<br/><br/>

# Password
`./src/services/passwordService.ts`

_Questions regarding toastService: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# Other Services
`./src/services/*.ts`

The other services are self-explanatory (e.g. user service for CRUD operations regarding the user model) and the function implementations depend solely on the backend. As mentioned in [serviceHelper](https://github.com/amplimindcc/frontend/wiki/Services#servicehelper) section the requests are kept minimalist as possible and do not implement any data processing or error handling.