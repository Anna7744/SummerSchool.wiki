## Xsolla Store SDK Nodes

### REST API

#### Update Virtual Items

Update the list of virtual items available for the configured project.


#### Update Item Groups

Update the list of item groups.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| Locale        |string | (optional) Desired payment locale. Leave empty to use the default value.  |


#### Update Inventory

Update the list of purchased virtual items.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |


#### Fetch Payment Token

Initiate item purchase session and fetch token for payment console.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |
| ItemSKU       |string | Desired item SKU. **Required.**                                           |
| Currency      |string | (optional) Desired payment currency. Leave empty to use the default value.    |
| Country       |string | (optional) Desired payment country ISO code. Leave empty to use the default value.       |
| Locale        |string | (optional) Desired payment locale. Leave empty to use the default value.                 |


#### Fetch Cart Payment Token

Initiate cart purchase session and fetch token for payment console.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |
| Currency      |string | (optional) Desired payment currency. Leave empty to use default value.    |
| Country       |string | (optional) Desired payment country ISO code. Leave empty to use default value.       |
| Locale        |string | (optional) Desired payment locale. Leave empty to use default value.                 |


#### Launch Payment Console

Open payment console for provided access token.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |

#### Check Order

Check a pending order status by its ID.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |
| OrderId       |int32  | Unique order ID.                                                           |

#### Create Cart

Create a new cart.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |

####  Clear Cart

Remove all items from the cart.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |

#### Update Cart

Update cart content.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |

#### Add To Cart

Add an item to the cart and change its quantity.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |
| ItemSKU       |string | Desired item SKU. **Required.**                                           |
| Quantity      |int32  | Quantity of the item that is being added. **Required.**                                |

#### Remove From Cart

Completely remove an item from the cart.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |
| ItemSKU       |string | Desired item SKU. **Required.**                                           |


### Data access

#### Get Store Controller

Get **XsollaStoreController** to use all store data access nodes. 

#### Get Virtual Items

Get the list of cached virtual items filtered by Category.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| GroupFilter   |string | Group ID to filter by. Leave empty to get **all items**.                  |

<details><summary>Example</summary>
  <img src="Documentation/store_getvirtualitems.png"></img>
</details>

#### Get Virtual Items Without Group

Get the list of cached virtual items without any Category provided.

#### Get Items Data

Get all cached items data, including groups info.

<details><summary>Example: Get all items info</summary>
  <img src="Documentation/store_getitemsdata.png"></img>
</details>

<details><summary>Example: Get groups info</summary>
  <img src="Documentation/store_getitemsgroups.png"></img>
</details>

#### Get Cart

Get cached cart data.

<details><summary>Example</summary>
  <img src="Documentation/store_getcart.png"></img>
</details>

#### Get Inventory

Get cached inventory data.

<details><summary>Example</summary>
  <img src="Documentation/store_getinventory.png"></img>
</details>

#### Get Pending PayStation URL

Get pending PayStation URL to be opened in browser.

#### Get Currency Library

Get the currency-format data table.


### Utilities

#### Format Price

Format store price using [currency-format library](https://github.com/xsolla/currency-format).

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| Amount        |float  | Amount of money                                                              |
| Currency      |string | Currency to apply                                                        |

<details><summary>Example</summary>
  <img src="Documentation/store_formatprice.png"></img>
</details>

