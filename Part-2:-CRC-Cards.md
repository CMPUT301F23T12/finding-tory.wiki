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


## Item