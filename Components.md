# Providers
### LangProvider
* context provider for the i18next locale and the AG Grid locale
* makes the API call and sets the contexts initially
* ensures consistent states across the site
* every child component has access to the provided contexts

### AuthProvider
* context provider for the authenticated context (=valid user) and authorized context (=valid admin)
* makes the API call and sets the contexts initially
* ensures consistent states across the site
* every child component has access to the provided contexts

<br/><br/>

# Wrappers

### ContentWrapper
* for consistent styling and layout

### UserAuthWrapper
* ensures user authentication
* blocks and reroutes users to login page if not authenticated
* reroutes admins to the admin page if trying to access user pages

### AdminAuthWrapper
* ensures admin authentication
* blocks and reroutes users to login page if not authenticated

# Custom Components

## Navigation

## Footer

## Error

## Language Selector

## Layout

## Loader

## LoaderPage

## Modal

## PasswordStrengthMeter

