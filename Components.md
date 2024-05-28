# Wrappers

### ContentWrapper
`./src/components/ContentWrapper`
* for consistent styling and layout

_Questions regarding ContentWrapper component: [@samuelhertrich](https://github.com/samuelhertrich), [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

### Context
`./src/components/Context`
Houses all Context providers used in the project to make state management more efficient and consistent.
- AGGridLocaleContext stores a key value map with the grid locale
- AuthenticatedContext stores a boolean with the users authentication status
- AuthorizedContext stores a boolean with the users authorization status
- LocaleContext stores a string with a two letter locale _(e.g. `'de'` or `'en'`)_

Every context component features a useContext.ts that can be imported by any component to use the Context.

_Questions regarding Context components: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

### UserAuthWrapper
* ensures user authentication
* blocks and reroutes users to login page if not authenticated
* reroutes admins to the admin page if trying to access user pages

_Questions regarding UserAuthWrapper component: [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

### AdminAuthWrapper
* ensures admin authentication
* blocks and reroutes users to login page if not authenticated

_Questions regarding AdminAuthWrapper component: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# Providers
### LangProvider
`./src/components/LangProvider`
* context provider for the i18next locale and the AG Grid locale
* makes the API call and sets the contexts initially
* ensures consistent states across the site
* every child component has access to the provided contexts

_Questions regarding LangProvider component: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

### AuthProvider
`./src/components/AuthProvider`
* context provider for the authenticated context (=valid user) and authorized context (=valid admin)
* makes the API call and sets the contexts initially
* ensures consistent states across the site
* every child component has access to the provided contexts

_Questions regarding AuthProvider component: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# Custom Components

## Navigation
`./src/components/ContentWrapper/Navigation`

_Questions regarding Navigation component: [@samuelhertrich](https://github.com/samuelhertrich), [@MysterionAutotronic](https://github.com/MysterionAutotronic), [@cwsyth](https://github.com/cwsyth), [@ImpyKid](https://github.com/ImpyKid)_

<br/><br/>

## Footer
`./src/components/ContentWrapper/Footer`
The footer shows links to the [amplimind page](https://amplimind.io/), the [imprint](https://amplimind.io/impressum/) and the [GitHub organization](https://github.com/amplimindcc) as well as a license text.

_Questions regarding Footer component: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## Error
`./src/components/Error`

_Questions regarding Error component: [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

## Language Selector
`./src/components/LanguageSelector`

_Questions regarding LanguageSelector component: [@ImpyKid](https://github.com/ImpyKid), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## Layout
`./src/components/Layout`

_Questions regarding Layout component: [@cwsyth](https://github.com/cwsyth), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## Loader
`./src/components/Loader`

_Questions regarding Loader component: [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

## LoaderPage
`./src/components/LoaderPage`

_Questions regarding LoaderPage component: [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

## Modal
`./src/components/Modal`
The Modal component is a customizable HTML dialog, that features a optional close body, and a custom body. It also features closing on pressing `Esc`. A polyfill is used to ensure compatibility with the testing environment and older browsers.

_Questions regarding Footer component: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## PasswordStrengthMeter
`./src/components/PasswordStrengthMeter`
The PasswordStrengthMeter component shows a password strength meter using [zxcvbn](https://www.npmjs.com/package/zxcvbn). It features the levels weak, fair, good and strong. It requires the **zxcvbn score** to be passed as a param.

_Questions regarding Footer component: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

