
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
> 2. [Set up](#installing-and-Setting-up-the-Plugin) the asset for your UE4 project.

> ### Demo
> The integration demo is available in the Xsolla Content > Maps > Demo folder. You can use it as an example.
> Default values for the Login Demo Scene:

> Login ID: e6dfaac6-78a8-11e9-9244-42010aa80004
> username: xsolla
> Email: support@xsolla.com
> Password: xsolla

### Installing and Setting up the Plugin

You can complete the following settings using the Github repository or Unreal Engine Marketplace.

To configure via [Unreal Engine Marketplace](https://www.unrealengine.com/marketplace/en-US/store):

1. Download the [Epic Games Launcher](https://www.epicgames.com/unrealtournament/download).
2. Go to **Epic Games Launcher > Unreal Engine > Marketplace** and search for **Xsolla Store SDK** there.
3. **Download** the plugin and **Install to Engine**.
4. Open your UE project in Unreal Editor.
5. **For Blueprint projects only**:
    1. Compile your UE project.
    2. Go to the **Content Browser** and add a New C++ Class with the None parent node.
6. Go to **Window > Plugins > Installed >Xsolla Store SDK** 


and fill in the **Login ID**, shown in Publisher Account > Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.
> 5. Launch the scene of the game. 
6. Use [JWT validation](#jwt-validation) to make authentication more secure (optional).
7. Design the user interface following the [tutorials](https://unity3d.com/ru/learn/tutorials/s/user-interface-ui).
8. Set up [events processing](#setting-up-events-processing).

To configure via Github repository:

1. **Clone** or **Download** **Xsolla Store Unity Asset** repository on Github.
2. Add a folder with **Xsolla Store Unity Asset** to your Unity project.
3. Go to **Windows > Xsolla > Edit Settings >Inspector** and fill in the **Login ID**, shown in Publisher Account > Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.
4. Launch the scene of the game. 
5. Use [JWT validation](#jwt-validation) to make authentication more secure (optional).
6. Design the user interface following the [tutorials](https://unity3d.com/ru/learn/tutorials/s/user-interface-ui).
7. Set up [events processing](#setting-up-events-processing).
