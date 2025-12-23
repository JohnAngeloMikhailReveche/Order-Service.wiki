# v31 - Added the OrderFeedbackController
**Added**
- OrderFeedbackController is now active, it consists of the following API endpoints: `POST feedback` , `GET admin/feedback/unread` , `PUT feedbackID/read` for `feedback`.

# v30 - Added a OrderFeedbackService for the Feedback System
**Added**
- `Order Feedback Service` for the Order Feedback System.
- Added the `CreateFeedback` , `ViewUnread` , `MarkUnread` methods which will be used through exposing an API Endpoint.

# v28 - Added the Order Feedback Model to the EFCore
**Added**
- Model for OrderFeedback Table
- Navigation for OrderFeedback in EFCore
- Enforcing PK and FK for OrderFeedback

# v27 - Added OrderFeedback Table for Database
**Added**
- OrderFeedback Table for OrderServiceDb
**Notes**
- Developers at this point must do the following:
1. Go to PMC (Package Manager Console)
2. Add-Migration Empty
3. Delete the file with the name Empty in the Migration Folder.
4. Update-Database
5. Check Database (Make sure all of the Tables are there.)

# v26 - Fuctions of Rider Deatils and Spacing of Containers
**Added**
- Function of Rider Details and Spacing of Containers

# v25 - Modified Cart Controller and Cart Service
**Deleted**
- Comment in the `RemoveItem` method in `CartService`

# v24 - Removed comment in RemoveItem
**Added**
- Added `cartItemID` , `userID` , `quantityToRemove` in RemoveItem in Cart API for a much more flexible control in removing quantities of the items in the cart of the user.

**Changes**
- Changed the parameter structure of the `RemoveItemFromCart` by adding `[FromRoute]` by defining the URL and `[FromQuery]` for optional querying, this will help for writing the URL for Frontend and other services if using this API.
- Changed the `RemoveItemFromCart` method in `CartService` because it previously deletes the `Item` in the `Cart` entirely which is not flexible and dynamic, so a few logic is added by removing quantities based on a parameter and if the quantity of the item that is being reduced becomes 0 or below, it will be removed from the `Cart`.
- Added recalculation of subtotal in cart because last update, when the item is removed from the cart, the subtotal never updates or recalculates.