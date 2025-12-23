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

# v25 - Removed comment in RemoveItem
**Deleted**
- Comment in the `RemoveItem` method in `CartService`

