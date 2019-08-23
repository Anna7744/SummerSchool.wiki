Xsolla Store UE4 SDK is used to integrate [Xsolla Store API](https://storeapi.docs.stoplight.io/) methods with apps based on [Unity](https://unity.com/).

Before using the asset, you need to set up Store and Login in your Publisher Account.
For the integration you will need **Project ID**, shown in Project settings >Project ID and **Login ID**, shown in Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.


The solution works for:
* Managing your in-game store
* Selling virtual items


To integrate Store UE4 SDK:
1. Set up the Virtual Items module in your Publisher Account:
    1. Go to Store > Virtual Items.
    2. Create item groups.
    3. Create items, specifying the following for each of them:
         1. One or more groups that the item should belong to.
         2. SKU.
         3. Name and short description.
         4. Prices in real and virtual currencies.
         5. Image.
    4. Turn on group display in Store.
2.  Download the asset from **Unity Assets Store** or **Github**.
3.  [Set up](#installing-and-Setting-up-the-Plugin) the asset for your Unity project.


## Demo

The integration demo is available in the **Content Browser > Xsolla Content > Demo** folder. You can use it as an example.

By default, demo uses Xsolla **Project ID** and **Login  ID** of pre-set Publisher Account project that has fully configured store.
Launch the **Login Demo scene**. If the authentication succeeds, the **Store Demo scene** will be opened for the default user and user’s pre-configured project.



Default values for the Login Demo Scene:
* Login ID: e6dfaac6-78a8-11e9-9244-42010aa80004
* username: xsolla
* Email: support@xsolla.com
* Password: xsolla
* Project ID = 44056

## Installing and Setting up the Plugin

