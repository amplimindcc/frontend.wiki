# Providers
`LangProvider.tsx`

<br/>

`AuthProvider.tsx`

<br/><br/>

# Wrappers

`ContentWrapper.tsx`
<br/>
* for consistent styling and layout

<br/>

`UserAuthWrapper.tsx`
<br/>
* ensures user authentication
* blocks and reroutes users to login page if not authenticated
* reroutes admins to the admin page if trying to access user pages

<br/>

`AdminAuthWrapper.tsx`
<br/>
* ensures admin authentication
* blocks and reroutes users to login page if not authenticated