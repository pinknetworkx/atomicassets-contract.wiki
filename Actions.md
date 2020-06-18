* **Admin actions**
  * [init](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#init)
  * [admincoledit](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#admincoledit)
  * [setversion](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#setversion)
  * [addconftoken](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#addconftoken)
* **Collection actions**
  * [createcol](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#createcol)
  * [setcoldata](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#setcoldata)
  * [addcolauth](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#addcolauth)
  * [remcolauth](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#remcolauth)
  * [addnotifyacc](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#addnotifyacc)
  * [remnotifyacc](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#remnotifyacc)
  * [setmarketfee](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#setmarketfee)
  * [forbidnotify](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#forbidnotify)
* **Schema actions**
  * [createschema](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#createschema)
  * [extendschema](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#extendschema)
* **Template actions**
  * [createtempl](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#createtempl)
  * [locktemplate](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#locktemplate)
* **Asset actions**
  * [mintasset](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#mintasset)
  * [setassetdata](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#setassetdata)
  * [announcedepo](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#announcedepo)
  * [withdraw](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#withdraw)
  * [backasset](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#backasset)
  * [burnasset](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#burnasset)
* **Transfer/ Offer actions**
  * [transfer](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#transfer)
  * [createoffer](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#createoffer)
  * [canceloffer](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#canceloffer)
  * [acceptoffer](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#acceptoffer)
  * [declineoffer](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#declineoffer)
  * [payofferram](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#payofferram)



***


# init

### Description:

Initializes the config and tokenconfigs table if it hasn't been initialized before, otherwise does nothing. Has to be called once after deploying the contract.

### Required Authorization:

**atomicassets** account.

***

# admincoledit

### Parameters:

| Type           | Name                          | Description                                                                                                                                |
|----------------|-------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| vector<[FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)> | **collection\_format\_extension** | Vector of [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)s to be added to the _collection\_format_ that is used to serialize collection data                                          |

### Description:

Adds one or more lines are added to the _collection_format_ value in the config singleton. These lines are used to serialize the data of collections.

### Required Authorization:

**atomicassets** account.

***

# setversion

### Parameters:

| Type           | Name               | Description                                                                                                                                |
|----------------|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| string         | **new\_version**       | New version string to be saved in the _tokenconfigs_ table                                                                               |

### Description:

Updates the version in the [tokenconfigs](https://github.com/eosio-standards-wg/tokenconfigs) table.

### Required Authorization:

**atomicassets** account.

***

# addconftoken

### Parameters:

| Type           | Name                | Description                                                            |
|----------------|---------------------|------------------------------------------------------------------------|
| name           | **token\_contract** | Contract that the token is stored in                     |
| symbol         | **token\_symbol**   | Symbol of the token                                      |

### Description:

Adds a new [TOKEN](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#token) to the _supported\_tokens_ vector in the config, which then makes it possible to back assets with the specified token.

### Required Authorization:

**atomicassets** account.

***

# createcol

### Parameters:

| Type           | Name                 | Description                                                                                                        |
|----------------|----------------------|--------------------------------------------------------------------------------------------------------------------|
| name           | **author**               | Account that creates the collections and can later modify it                                                   |
| name           | **collection\_name**     | Name of the collection                                                                                         |
| bool           | **allow\_notify**        | If this is set to false, it won't be possible to add accounts to the _notify\_accounts_ vector. This solves the problem of _notify\_accounts_ theoretically being able to block transfers by making the transactions throw, at the expense of notifications.                |
| vector<name>   | **authorized\_accounts** | Vector of account names that are authorized to create/ edit both templates and assets of this collection             |
| vector<name>   | **notify\_accounts**     | Vector of accounts that will get notified of any actions related to this collection \([More Info](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Notifications)\)                  |
| double         | **market\_fee**          | 	3rd party marketplaces are encouraged to take this fee out of every asset sale of this collection and make it available to the collection's author                                                                                         |
| [ATTRIBUTE_MAP](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#attribute_map) | **data**                 | Data that the collection is initialized with, to be serialized with the _collection\_format_ specified in the config table |

### Description:

Creates a new collection. Collection names must be unique, so no other collection with the name _**\<collection\_name\>**_ can exist. Collections also can't have the name of an account that exists on the blockchain, except if the action has the authorization of that account.

### Required Authorization:

_**\<author\>**_

***

# setcoldata

### Parameters:

| Type           | Name             | Description                                                                     |
|----------------|------------------|---------------------------------------------------------------------------------|
| name           | **collection\_name** | Collection to set the data of                                   |
| [ATTRIBUTE_MAP](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#attribute_map) | **data**             | Data to be serialized with the _collection\_format_ specified in the config table |                              |

### Description:

Updates/ sets the data of a collection.

### Required Authorization:

Author of the collection

***

# addcolauth

### Parameters:

| Type           | Name             | Description                                                       |
|----------------|------------------|-------------------------------------------------------------------|
| name           | **collection\_name** | Name of the collection                                        |
| name           | **account\_to\_add** | Account to add to the _authorized\_accounts_ vector |

### Description:

Adds an account to the _authroized\_accounts_ vector of a collection.

### Required Authorization:

Author of the collection

***

# remcolauth

### Parameters:

| Type           | Name                | Description                                                            |
|----------------|---------------------|------------------------------------------------------------------------|
| name           | **collection\_name**    | Name of the collection                                             |
| name           | **account\_to\_remove** | Account to remove from the _authorized\_accounts_ vector |

### Description:

Removes an account from the _authroized\_accounts_ vector of a collection.

### Required Authorization:

Author of the collection

***

# addnotifyacc

### Parameters:

| Type           | Name             | Description                                                       |
|----------------|------------------|-------------------------------------------------------------------|
| name           | **collection\_name** | Name of the collection                                        |
| name           | **account\_to\_add** | Account to add to the _notify\_accounts_ vector |

### Description:

Adds an account to the _notify\_accounts_ vector of a collection.

### Required Authorization:

Author of the collection

***

# remnotifyacc

### Parameters:

| Type           | Name                | Description                                                            |
|----------------|---------------------|------------------------------------------------------------------------|
| name           | **collection\_name**    | Name of the collection                                             |
| name           | **account\_to\_remove** | Account to remove from the _notify\_accounts_ vector |

### Description:

Removes an account from the _notify\_accounts_ vector of a collection.

### Required Authorization:

Author of the collection

***

# setmarketfee

### Parameters:

| Type           | Name                | Description                                                            |
|----------------|---------------------|------------------------------------------------------------------------|
| name           | **collection\_name**    | Name of the collection                                             |
| double         | **market\_fee**         | New market\_fee of the collection |

### Description:

Sets the market\_fee of a collection. 3rd party marketplaces are encouraged to take this fee out of every asset sale of this collection and make it available to the collection's author.

### Required Authorization:

Author of the collection

***

# forbidnotify

### Parameters:

| Type           | Name                | Description                                                            |
|----------------|---------------------|------------------------------------------------------------------------|
| name           | **collection\_name**    | Name of the collection                                             |

### Description:

Sets the _allow\_notify_ value of a collection to false if it has previously been true. Only possible if the _notify_accounts_ vector of the collection is empty.

### Required Authorization:

Author of the collection

***

# createschema

### Parameters:

| Type           | Name           | Description                                                                                                                         |
|----------------|----------------|-------------------------------------------------------------------------------------------------------------------------------------|
| name           | **authorized_creator** | Account createing this schema                                                                |
| name           | **collection\_name**   | Name of the collection that this schema belongs to                                                                                                              |
| name           | **schema\_name**   | Name of the schema                                                                                                              |
| vector<[FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)> | **schema\_format** | Vector of [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)s that the schema is initialized with\. Each [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format) describes one attribute that can be serialized by this schema\. |

### Description:

Creates a new schema. Schema names must be unique within the parent collection. Schemas also can't have the name of an account that exists on the blockchain, except if the action has the authorization of that account.

### Required Authorization:

_**\<authorized\_creator\>**_, who needs to be in the _authorized_accounts_ vector of the collection that the schema belongs to

***

# extendschema

### Parameters:

| Type           | Name                      | Description                                                                                                                    |
|----------------|---------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| name           | **authorized_editor** | Account editing / extending this schema                                                                |
| name           | **collection\_name**   | Name of the collection that the schema belongs to                                                                                                              |
| name           | **schema\_name**              | Schema to extend                                                                                               |
| vector<[FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)> | **schema\_format\_extension** | Vector of [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)s that the schema is extended by\. Each FORMAT describes one attribute that can be serialized by this schema\. |

### Description:

Extends the format of an existing schema.

### Required Authorization:

_**\<authorized\_editor\>**_, who needs to be in the _authorized_accounts_ vector of the collection that the schema belongs to

***

# createtempl

### Parameters:

| Type           | Name                | Description                                                                                   |
|----------------|---------------------|-----------------------------------------------------------------------------------------------|
| name           | **authorized\_creator** | Account creating the template                                                                  |
| name           | **collection\_name**    | Collection this template and any child assets belong to                                         |
| name           | **schema\_name**        | Schema that is used for data serialization for this template and any child assets               |
| bool           | **transferable**        | Determines if child assets are transferable                                                   |
| bool           | **burnable**            | Determines if child assets are burnable                                                       |
| uint32\_t      | **max\_supply**         | Maximum amount of child assets that this template can mint\. 0 if there should not be a maximum |
| [ATTRIBUTE_MAP](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#attribute_map) | **immutable\_data**     | Data that can not be changed after creating the template                                        |


### Description:

Creates a new template.

### Required Authorization:

_**\<authorized\_creator\>**_, who needs to be in the _authorized_accounts_ vector of the specified collection

***

# locktemplate

### Parameters:

| Type           | Name                      | Description                                                                                                                    |
|----------------|---------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| name           | **authorized_editor** | Account locking the template                                                                |
| name           | **collection\_name**   | Name of the collection that the template belongs to                                                                                                              |
| uint32_t       | **template\_id**      | ID of the template                                                                                               |


### Description:

Locks a template, by setting its _max\_supply_ to the current _issued\_supply_, which means that no further assets of this template can be minted

### Required Authorization:

_**\<authorized\_editor\>**_, who needs to be in the _authorized_accounts_ vector of the collection that the template belongs to

***

# mintasset

### Parameters:

| Type           | Name               | Description                                           |
|----------------|--------------------|-------------------------------------------------------|
| name           | **authorized\_minter** | Account minting the asset                             |
| name           | **collection\_name** | Collection that the asset belongs to                             |
| name           | **schema\_name** | Schema that the asset belongs to                             |
| int32\_t      | **template\_id**          | ID of the template referenced, or -1 if no template is referenced                       |
| name           | **new\_asset\_owner**         | Account that will own the minted asset                |
| [ATTRIBUTE_MAP](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#attribute_map) | **immutable\_data**    | Data that can not be changed after creating the asset |
| [ATTRIBUTE_MAP](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#attribute_map) | **mutable\_data**      | Data that can be changed after creating the asset     |
| vector\<asset\> | **tokens\_to\_back** | Vector of tokens that should be [backed to the asset](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Backing-Tokens). This functionality is equivalent to minting the asset and then calling the [backasset](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#backasset) action for each of the tokens to back.                             |

### Description:

Mints (creates) a new asset. The RAM cost is paid by _**\<authorized\_minter\>**_.

### Required Authorization:

_**\<authorized\_minter\>**_, who needs to be in the _authorized_accounts_ vector of the collection that the parent template belongs to

***

# setassetdata

### Parameters:

| Type           | Name               | Description                     |
|----------------|--------------------|---------------------------------|
| name           | **authorized\_editor** | Account editing the asset       |
| name           | **owner**              | Account owning the asset        |
| uint64\_t      | **asset\_id**          | ID of the asset                 |
| [ATTRIBUTE_MAP](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#attribute_map) | **new\_mutable\_data** | Data to set the mutable data to |

### Description:

Updates/ sets the mutable data of an asset.

### Required Authorization:

_**\<authorized\_editor\>**_, who needs to be in the _authorized_accounts_ vector of the collection that the asset's parent template belongs to

***

# announcedepo

### Parameters:

| Type           | Name               | Description                     |
|----------------|--------------------|---------------------------------|
| name           | **owner**              | Account owning the asset        |
| symbol         | **symbol\_to\_announce** | Symbol that is added to the _quantities_ vector in the owner's [balances](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#balances) table row |

### Description:

Adds a zero value asset with the specified symbol to the _quantities_ vector in the _owner_'s [balances](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#balances) table row. If no [balances](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#balances) table row exists for the _owner_, a new one is created.

Because doing this costs RAM, this can't be done directly in the receipt of a transfer action. Therefore, using this action, a zero value asset is first added to _owner_'s balance (taking up more RAM than before) so that then in the transfer action meant to deposit tokens, this zero value asset can be modified instead of having to add a new one.

**Note:** To pass a symbol to eosio as a string, use the following format: \<precision\>,\<symbol\_code\>

So for example: "8,WAX"

### Required Authorization:

_**\<owner\>**_

***

# withdraw

### Parameters:

| Type           | Name               | Description                     |
|----------------|--------------------|---------------------------------|
| name           | **owner**              | Account owning the asset        |
| asset          | **token\_to\_withdraw** | Token to withdraw from the _owner_'s balance |

### Description:

Withdraws tokens that have previously been deposited. Ideally, this shouldn't have to be used if you only deposit tokens as required when backing assets.

### Required Authorization:

_**\<owner\>**_

***

# backasset

### Parameters:

| Type           | Name               | Description                     |
|----------------|--------------------|---------------------------------|
| name           | **payer**          | Account paying for the tokens that are backed        |
| asset          | **asset\_owner**   | Owner of the asset that gets backed |
| asset          | **asset\_id**      | ID of the asset that gets backed |
| asset          | **token\_to\_back** | Token that the asset is backed with |

### Description:

Backs an asset with a fungible token. The _back\_quantity_ is deducted from _payer_'s balance.

After the asset is backed, _payer_ also pays for the full RAM cost of the asset.

[More Info on backing tokens](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Backing-tokens)

### Required Authorization:

_**\<payer\>**_

***

# burnasset

### Parameters:

| Type      | Name      | Description              |
|-----------|-----------|--------------------------|
| name      | **asset\_owner** | Account owning the asset |
| uint64\_t | **asset\_id** | ID of the asset          |

### Description:

Burns (deletes) an asset. If there previously were core tokens backed for this asset, these core tokens are transferred to _**\<owner\>**_.

**Note:** Burning an asset does not decrement the _issued_supply_ of the parent template.

### Required Authorization:

_**\<owner\>**_

***

# transfer

### Parameters:

| Type              | Name       | Description                                    |
|-------------------|------------|------------------------------------------------|
| name              | **from**       | Account to transfer assets from            |
| name              | **to**         | Account to transfer assets to              |
| vector<uint64\_t> | **asset\_ids** | Vector of asset ids that are to be transferred |
| string            | **memo**       | Memo attached to the transaction      |

### Description:

Transfers one or more assets from one account to another. If the recipient did not previously own any assets, the sender pays the **112 bytes** of RAM to create the recipient's scope in the assets table.

**Note:** Both _**\<from\>**_ and _**\<to\>**_ are notified using _require_recipient()_.

### Required Authorization:

_**\<from\>**_

***

# createoffer

### Parameters:

| Type              | Name                  | Description                                                    |
|-------------------|-----------------------|----------------------------------------------------------------|
| name              | **sender**                | Account creating/ sending the offer                            |
| name              | **recipient**             | Account receiving the offer                                    |
| vector<uint64\_t> | **sender\_asset\_ids**    | Vector of asset ids that the sender will give to the recipient |
| vector<uint64\_t> | **recipient\_asset\_ids** | Vector of asset ids that the recipient will give to the sender |
| string            | **memo**                  | Memo attached to the trade offer                               |

### Description:

Creates a two sided trade offer, that _**\<recipient\>**_ can accept or decline. If the offer is accepted, the assets will automatically be transferred to the respective sides.

**Note:** Both _**\<sender\>**_ and _**\<recipient\>**_ are notified using _require_recipient()_.

**Note:** Only a single asset needs to be included in a trade offer. That means that offers with one side empty are possible.

**Note:** An offer's validity is checked when they are created, but they are not automatically deleted when they become invalid (because one of the sides loses ownership of at least one of the items included in the offer).

### Required Authorization:

_**\<sender\>**_

***

# canceloffer

### Parameters:

| Type      | Name      | Description     |
|-----------|-----------|-----------------|
| uint64\_t | **offer\_id** | ID of the offer |

### Description:

Cancels (deletes) an offer.

**Note:** Both the offer sender and recipient are notified using _require_recipient()_.

### Required Authorization:

Sender of the offer

***

# acceptoffer

### Parameters:

| Type      | Name      | Description     |
|-----------|-----------|-----------------|
| uint64\_t | **offer\_id** | ID of the offer |

### Description:

Accepts an offer. The assets included in the offer are automatically transferred to the respective sides.

**Note:** Both the offer sender and recipient are notified using _require_recipient()_.

### Required Authorization:

Recipient of the offer

***

# declineoffer

### Parameters:

| Type      | Name      | Description     |
|-----------|-----------|-----------------|
| uint64\_t | **offer\_id** | ID of the offer |

### Description:

Declines (deletes) an offer.

**Note:** Both the offer sender and recipient are notified using _require_recipient()_.

### Required Authorization:

Recipient of the offer

***

# payofferram

### Parameters:

| Type      | Name      | Description     |
|-----------|-----------|-----------------|
| name      | **payer**     | account who will pay for the RAM |
| uint64\_t | **offer\_id** | ID of the offer |

### Description:

Pays for the RAM cost of an offer. The intended purpose for this is to allow dapps to pay for the RAM of offers of their users.

### Required Authorization:

_**\<payer\>**_