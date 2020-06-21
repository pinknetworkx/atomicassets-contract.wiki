* [collections](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#collections)
* [schemas](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#schemas)
* [templates](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#templates)
* [assets](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#assets)
* [offers](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#offers)
* [balances](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#balances)
* [config](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#config)
* [tokenconfigs](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#tokenconfigs)

***
# collections
**(Single Scope: atomicassets)**

| Type             | Name                 | Description                                                                                                                                                                             |
|------------------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name             | **collection\_name**     | Name of the collection                                                                                                                                                                  |
| name             | **author**               | Author of the collection                                                                                                                                                                |
| bool             | **allow_notify**         | If this is set to true, it isn't possible to add accounts to the _notify\_accounts_ vector.                                                                                                                                                                |
| vector\<name\>     | **authorized\_accounts** | Vector of account names\. Only these accounts can create new templates of this collection, mint assets of this collection and edit the mutable data of templates/ assets of this collection\. |
| vector\<name\>     | **notify\_accounts**     | Vector of account names\. These accounts get notified on the blockchain of any actions related to this collection\. \([More Info](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Notifications)\)                                                       |
| double             | **market_fee**         | 3rd party marketplaces are encouraged to take this fee out of every asset sale of this collection and make it available to the collection's author                                                                                                                                                                |
| vector<uint8\_t> | **serialized\_data**     | [Serialized data](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Serialization#data-serialization) of collection info\. The "collection\_format" in the config table is used for serialization\.                                                                           |


# schemas
**(Scope: \<collection_name\>)**

| Type           | Name         | Description                                                                                   |
|----------------|--------------|-----------------------------------------------------------------------------------------------|
| name           | **schema\_name** | Name of the schema                                                                            |
| vector<[FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)> | **format**       | Vector of [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)s\. Each [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format) describes one attribute that can be serialized by this schema\. |

# templates
**(Scope: \<collection_name\>)**

| Type             | Name                        | Description                                                                                                           |
|------------------|-----------------------------|-----------------------------------------------------------------------------------------------------------------------|
| int32\_t        | **template\_id**                  | Unique auto incrementing id                                                                                           |
| name             | **schema\_name**                | Schema that is used for data serialization for this template and any child assets                                       |
| bool             | **transferable**                | Determines if child assets are transferable                                                                           |
| bool             | **burnable**                    | Determines if child assets are burnable                                                                               |
| uint32_t         | **max\_supply**                 | Maximum amount of child assets that can be minted \. 0 if there is no max supply\. |
| uint32_t         | **issued\_supply**              | Amount of child assets that have been minted so far         |
| vector<uint8\_t> | **immutable\_serialized\_data** | [Serialized data](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Serialization#data-serialization) that can not be changed after creating the template                                                     |

# assets
**(Scope: \<owner\>)**

| Type             | Name                        | Description                                                         |
|------------------|-----------------------------|---------------------------------------------------------------------|
| uint64\_t        | **asset\_id**                    | Unique auto incrementing id \(starting with 2^40\)                  |
| name             | **collection\_name**             | Collection that this asset belongs to                              |
| name             | **schema\_name**                 | Schema that this asset belongs to                                  |
| int32\_t         | **template\_id**                  | ID of the parent template\. -1 if no template is referenced\.                                             |
| name             | **ram\_payer**                  | Account that currently pays for the RAM of this table entry         |
| vector<asset>    | **backed\_tokens**              | Vector of tokens that have been backed to this asset \([More Info](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Backing-tokens)\) |
| vector<uint8\_t> | **immutable\_serialized\_data** | [Serialized data](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Serialization#data-serialization) that can not be changed after creating the asset    |
| vector<uint8\_t> | **mutable\_serialized\_data**   | [Serialized data](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Serialization#data-serialization) that can be changed after creating the asset        |

# offers
**(Single Scope: atomicassets)**

**Note:** An offer's validity is checked when it is created, but it is not automatically deleted when it becomes invalid (because one of the sides loses ownership of at least one of the items included in the offer).

| Type              | Name                  | Description                                                    |
|-------------------|-----------------------|----------------------------------------------------------------|
| uint64\_t         | **offer\_id**                    | Unique auto incrementing id                                    |
| name              | **offer\_sender**         | Account name of the offer sender \(creator\)                   |
| name              | **offer\_recipient**      | Account name of the offer recipient                            |
| vector<uint64\_t> | **sender\_asset\_ids**    | Vector of asset ids that the sender will give to the recipient |
| vector<uint64\_t> | **recipient\_asset\_ids** | Vector of asset ids that the recipient will give to the sender |
| string            | **memo**                  | A memo that can be used to attach messages to trade offers     |
| name              | **ram\_payer**            | The account paying for the RAM of this table row              |

# balances
**(Single Scope: atomicassets)**

**Note:** The tokens that can be deposited to the balance are defined in the _supported\_tokens_ field of the [config](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#config) singleton.

| Type              | Name                  | Description                                                     |
|-------------------|-----------------------|-----------------------------------------------------------------|
| name              | **owner**                 | Account of the owner                                        |
| vector\<asset\>   | **quantities**            | vector containing the assets that were deposited by _owner_ |

# config
**Singleton**

| Type           | Name               | Description                                                                                                                                |
|----------------|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| uint64\_t      | **asset\_counter**     | ID that the next asset created will have                                                                                                   |
| int32\_t       | **template\_counter**    | ID that the next template created will have                                                                                                   |
| uint64\_t      | **offer\_counter**     | ID that the next offer created will have                                                                                                   |
| vector<[FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)> | **collection\_format** | Vector of [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)s that are used to serialize collection data\. Each [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format) describes one attribute that can be serialized by this schema\. |
| vector<[TOKEN](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#token)>      | **supported\_tokens**     | A vector that includes all tokens that can be backed to assets                                                                                                   |

# tokenconfigs
**Singleton**

This singleton is needed to comply with the tokenconfigs standard: [https://github.com/eosio-standards-wg/tokenconfigs](https://github.com/eosio-standards-wg/tokenconfigs)

| Type           | Name               | Description                                                                                                                                |
|----------------|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| name           | standard           | Name of the standard \(= atomicassets\)                                                                                                    |
| string         | version            | Version of the standard                                                                                                                    |