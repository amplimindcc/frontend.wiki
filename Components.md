# Providers
### LangProvider

### AuthProvider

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