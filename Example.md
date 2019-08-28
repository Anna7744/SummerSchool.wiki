### Adding Item To Cart
Call the **AddItemToCart** method to add a certain virtual item to the cart or change its current quantity. It can be used for both increasing and decreasing number of items in the cart.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| cartId **Required**| string | Identifier of the cart in which the item is added/updated.|
| itemSku **Required**| string | Identifier of the item which is added/updated in the specified cart.|
| quantity **Required**| int | New quantity value of the item that is added/updated in the cart.|

Set up events processing:

| Event name  | Description |
| :--- | :--- |
| onSuccess **Optional**| Callback triggered when the request for adding the virtual item to the cart or updating its quantity is successfully completed.|
| onError **Optional**|  Callback triggered if an error occurs during the adding of the virtual item to the cart or updating its quantity. See **Error** description for more details.|

Note that the system allows you to set an item quantity equal to zero. In this case the item **will be added to the receipt** of your purchase. To prevent it from happening, check that there are no products with the quantity equal to zero in the cart.












## Setting up SDK Methods

SDK methods can be accessed via the **Instance** property of the **XsollaStore** class which implements singleton pattern.

### Getting Items List
Call the **GetListOfItems** method to obtain the full list of virtual items added to your Store. Provide logic for processing parameters received in the **onSuccess** callback.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| onSuccess **Required**| Action<StoreItems> | Callback triggered when the request for getting a list of virtual items is successfully completed. It sends the **StoreItems** object with the corresponding data.|
| onError **Optional**| Action<Error> | Callback triggered if an error occurs during the request for a list of virtual items. See **Error** description for more details.|

### Creating Cart
Call the **CreateNewCart** method to create a new cart for virtual items to be purchased. As a result, you will receive an identifier of the newly created cart which will be used later for adding/removing items.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| onSuccess **Required**| Action<StoreItems> | Callback triggered when the request for creating a new cart is successfully completed. It sends the **Cart** object which contains a unique identifier within the project.|
| onError **Optional**| Action<Error> | Callback triggered if an error occurs during the request for a list of virtual items. See **Error** description for more details.|


### Adding Item To Cart
Call the **AddItemToCart** method to add a certain virtual item to the cart or change its current quantity. It can be used for both increasing and decreasing number of items in the cart.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| cartId **Required**| string | Identifier of the cart in which the item is added/updated.|
| itemSku **Required**| string | Identifier of the item which is added/updated in the specified cart.|
| quantity **Required**| int | New quantity value of the item that is added/updated in the cart.|
| onSuccess **Optional**| Action | Callback triggered when the request for adding the virtual item to the cart or updating its quantity is successfully completed.|
| onError **Optional**| Action<Error> | Callback triggered if an error occurs during the adding of the virtual item to the cart or updating its quantity. See **Error** description for more details.|

Note that the system allows you to set an item quantity equal to zero. In this case the item **will be added to the receipt** of your purchase. To prevent it from happening, check that there are no products with the quantity equal to zero in the cart.

### Removing Item From Cart

Call the **RemoveItemFromCart** method to remove a virtual item from the cart.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| cartId **Required**| string | Identifier of the cart in which the item is added/updated.|
| itemSku **Required**| string | Identifier of the item which is added/updated in the specified cart.|
| onSuccess **Optional**| Action | Callback triggered when the request for removing the virtual item from the cart is successfully completed.|
| onError **Optional**| Action<Error> | Callback triggered if an error occurs during the removing of the virtual item from the cart. See **Error** description for more details.|


### Getting Cart Items List

Call the **GetCartItems** method to obtain the full list of virtual items stored in the specified cart. Provide logic for processing parameters received in **onSuccess** callback.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| cartId **Required**| string | Identifier of the cart to get the content of.|
| onSuccess **Required**| Action<CartItems>| Callback triggered when the request for getting a list of virtual items from the cart is successfully completed. It sends the **CartItems** object with the corresponding data.|
| onError **Optional**| Action<Error> | Callback triggered when an error occurs during the getting of the list of virtual items from the cart. See **Error** description for more details.|

### Clearing Cart

Call the **ClearCart** method to remove all the content of the specified cart.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| cartId **Required**| string | Identifier of the cart to get the content of.|
| onSuccess **Optional**| Action | Callback triggered when the request for clearing the cart is successfully completed.|
| onError **Optional**| Action<Error> | Callback triggered when an error occurs during the clearing of the cart. See **Error** description for more details.|

### Item purchase
Call the **BuyItem** method to initiate a quick purchase of the specified virtual item without adding it to the cart. 

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| itemId **Required**| string | Identifier of the item to be purchased.|
| onSuccess **Required**| Action<PurchaseData>| Callback triggered after the initiation of the purchase. It receives the **PurchaseData** object with the order identifier. Order ID can be used to track its status.|
| onError **Optional**| Action<Error> | Callback triggered when an error occurs during the purchase of a virtual item. See **Error** description for more details.|
| purchaseParams **Optional**| purchaseParams | Extra parameters allowing to specify a currency, locale and country of the purchase.|

### Cart purchase

Call the **BuyCart** method to initiate a purchase of all items in the cart.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| cartId **Required**| string | Identifier of the cart the content of which should be purchased.|
| onSuccess **Required**| Action<PurchaseData>| Callback triggered after the initiation of the purchase. It receives the **PurchaseData** object with the order identifier. Order ID can be used to track its status.|
| onError **Optional**| Action<Error> | Callback triggered when an error occurs during the purchase of the cart content. See **Error** description for more details.|
| purchaseParams **Optional**| purchaseParams | Extra parameters allowing to specify a currency, locale and country of the purchase.|

### Checking order status

Call the **CheckOrderStatus** method to check if the purchase has already been processed.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| orderId **Required**| int | Identifier of the order to be verified.|
| onSuccess **Required**| Action<OrderStatus> | Callback triggered when the request for checking the order status is successfully completed.|
| onError **Optional**| Action<Error> | Callback triggered when an error occurs during the purchase of the cart content. See **Error** description for more details.|

### Getting Inventory Items
Call the **GetInventoryItems** method to obtain the full list of virtual items added to your inventory. Provide logic for processing parameters in **onSuccess** callback.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Identifier of the project from Publisher Account.|
| onSuccess **Required**| Action<InventoryItems> | Callback triggered when the request for getting the list of virtual items is successfully completed. It sends the **StoreItems** object with the corresponding data.|
| onError **Optional**| Action<Error> | Callback triggered when an error occurs during the request for the list of virtual items. See **Error** description for more details.|


