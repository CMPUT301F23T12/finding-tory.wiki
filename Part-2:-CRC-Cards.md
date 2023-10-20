# CRC Cards for Part 2

## User Profile


## Ledger

### Ledger
|Responsibilities|Collaborators|
|:-|:-|
|Underlying storage for all of a user’s inventories|User|
|Can add or remove inventories from the underlying list|Inventory|
||LedgerActivity|

### LedgerActivity
|Responsibilities|Collaborators|
|:-|:-|
|Shows a list of all the Inventories contained in the user’s Ledger|Ledger|
|Navigates to viewing a particular inventory on click|User|
|Allows a user to delete an inventory from the Ledger on long-press|Inventory|
|Navigates to viewing the user’s profile info when clicking the profile pic|InventoryActivity|
|Allows a user to add a new inventory to the ledger via Add button|CreateInventoryFragment|
||DeleteInventoryFragment|

### CreateInventoryFragment
|Responsibilities|Collaborators|
|:-|:-|
|Shows a popup allowing the user to create a new Inventory as part of their Ledger|Ledger|
|Allows the user to give the Inventory a custom name|Inventory|
|Allows the user to cancel creating a new Inventory|InventoryActivity|

### DeleteInventoryFragment
|Responsibilities|Collaborators|
|:-|:-|
|Shows a popup confirming the user deletes an Inventory|Ledger|
|Deletes the selected inventory on confirm. Updates the Ledger and DB||


## Inventory

### Inventory
|Responsibilities|Collaborators|
|:-|:-|
|Contains list of items | Item |
|Sorts list of item ||
|Filters list of items ||


### InventoryActivity
|Responsibilities|Collaborators|
|:-|:-|
|Create New Inventory| Inventory |
|Displays the items in the given inventory and allows user to click on to view items | InventoryViewItem |
|Displays the filter button that allows the user to filter by item attributes | InventoryFilterFragment |
|Displays the sort button that allows the user to sort item attributes | InventorySortFragment |
|Add new item into inventory | InventoryAddItem |
|Create item adds item to the inventory||
|Allows the user to search for items using item attributes ||
|Shows the user an estimate of the total value of the inventory ||
|Searches the inventory for the item title||


## Item

### Item
|Responsibilities|Collaborators|
|:-|:-|
|Stores a brief description of the item||
|Stores a comment of the item||
|Stores the creation date of the item||
|Stores the serial-number of the item||
|Stores the make of the item||
|Stores the estimated value of the item||
|Stores the model of the item||
|Stores the tags of the item||
|Stores attached images||

### ItemViewActivity
|Responsibilities|Collaborators|
|:-|:-|
|Displays details of an item such as title, description, comment, make, date added, value, images, and tags.|Item|
|Receives input for user clicking a button to delete an item|DeleteItemFragment|
|Receives input for user clicking a button to edit an item|EditItemFragment|

### ItemEditActivity
|Responsibilities|Collaborators|
|:-|:-|
|Displays the previously stored values obtained from item|Item|
|Receives user input for adding images to item|MediaFragment|
|Allows scanning for serial numbers from barcodes|Scanner|
|Allows removing and adding of the item’s tags||
|Allows manual edits on all stored elements||
|Receives user input to cancel the edits||
|Receives user input to save the new edits||

### MediaFragment
|Responsibilities|Collaborators|
|:-|:-|
|Allows user selection for getting an image from gallery or camera|AndroidGallery|
||AndroidCamera|

### MediaFragment
|Responsibilities|Collaborators|
|:-|:-|
|Allows user selection for getting an image from a gallery or camera. Open external android app.|AndroidGallery|
||AndroidCamera|

### Scanner
|Responsibilities|Collaborators|
|:-|:-|
|Connects to a OCR model that recognizes text from images||
|Automatically identifies serial numbers from a given image||
