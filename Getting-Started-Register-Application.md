# Register Your Application With Azure AD

> This task is not absolutely necessary for every Teams application. But, if you want to have Azure AD authenticate your user or get access tokens to call APIs from your application, you need to register the application with Azure AD.

To leverage all the features of Blazorade Teams, you need to register your application with Azure AD. Registering an application is documented in the [Azure Active Directory documentation](https://docs.microsoft.com/azure/active-directory/develop/quickstart-register-app). A few things are worth to notice though.

## Tenant

Normally, Teams applications are developed for the users of a single organization, and in some cases for any external users that have been invited as guests to that organization. In such cases, the application that you register can be a single-tenant application, which means that only the users in the organization where the application is registered can sign in to the application.

However, since Blazorade Teams uses [MSAL](https://github.com/AzureAD/microsoft-authentication-library-for-js) to authenticate users with, you could build a multi-tenant application, and even use consumer accounts. That is a bit more advanced topic though.

## Platform

After you have registered your application, select the **Authentication** section for the application and add a platform. The platform that you need to select is **Single-page application**. On the single-page application configuration panel, configure the Redirect URI of your application. That is always the root of your application, for instance https://yourteamsapp.azurewebsites.net/

While you are developing the application, you should set the Redirect URI to the local URL of your development environment. That can be something like https://localhost:5001. Note that you should have your application running on HTTPS, and not just HTTP.

> There's a lot of writing about developing Teams application locally, and using ngrok as a reverse proxy to tunnel a public URL to a local URL on your machine, like localhost:5001. That does not apply to tab applications, since they are loaded by the Teams client (desktop or web) on your local machine, so you don't need to use ngrok for tab applications. However, if you are developing bots or message extensions, then you need to use ngrok.

Also make sure that you check both **access tokens** and **ID tokens** when configuring the platform, if you wish to have those available in your application.

## API Permissions

If you want to access an API from your Teams application, you need to configure those permissions on your application. You do this in the **API permissions** section of your application registration.

If your application only accesses APIs while the user is using your application, you should typically go for delegated permissions. These permissions allow your application to act on behalf of the logged in user. In these cases, you don't have to worry about authorization, since the API you are calling is taking care of that for you.

By default, when you register an application in Azure AD, it will always have the `User.Read` permission to Microsoft Graph. The first time each user signs in to your application, Blazorade Teams will show a dialog where the user will have to consent to that permission (and any additional permission you add) before your application will get the tokens issued by Azure AD.

### Admin Consent

If you don't want your users to have to consent to the permissions required by your application, even just for the first time, you consent to the permissions on behalf of all users in your organization. You do this on the **API permissions** page for your application. First, you specify the permissions the applicaiton needs, and then click the **Grant admin consent for [your tenant display name]** link above the permissions list.
