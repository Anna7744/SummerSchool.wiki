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
