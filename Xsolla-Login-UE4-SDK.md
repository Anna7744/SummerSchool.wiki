
Xsolla Login UE4 SDK is used to integrate [Xsolla Login API](https://developers.xsolla.com/api/v2/login/) methods with apps based on [Unreal Engine](https://www.unrealengine.com/).

Before using the asset, you need to set up Login in your Publisher Account. For the integration you will need **Login ID**, shown in Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.

Main features:
* Sign-in via login and password
* Signup
* Email confirmation
* Password reset

The solution works for:
* storing user data at Xsolla’s side
* authentication via email/username and password

To integrate Login Unity SDK:
1. Set up Login in your Publisher Account:
    1. Create a new Login and specify a Login name.
    2. Go to General settings > URL block.
    3. Specify the Callback URL to redirect the user to after authentication.
    4. Select the Xsolla storage in the User data storage block.
2. [Set up](#installing-and-Setting-up-the-Plugin) the asset for your UE4 project.