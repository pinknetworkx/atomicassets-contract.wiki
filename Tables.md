* [schemes](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#schemes)
* [collections](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#collections)
* [presets](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#presets)
* [assets](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#assets)
* [offers](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#offers)
* [config](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#config)
* [tokenconfigs](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#tokenconfigs)

***

# schemes
**(Single Scope: atomicassets)**

| Type           | Name         | Description                                                                                   |
|----------------|--------------|-----------------------------------------------------------------------------------------------|
| name           | **scheme\_name** | Name of the scheme                                                                            |
| name           | **author**       | Author of the scheme                                                                          |
| vector<[FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)> | **format**       | Vector of [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)s\. Each [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format) describes one attribute that can be serialized by this scheme\. |

# collections
**(Single Scope: atomicassets)**

| Type             | Name                 | Description                                                                                                                                                                             |
|------------------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name             | **collection\_name**     | Name of the collection                                                                                                                                                                  |
| name             | **author**               | Author of the collection                                                                                                                                                                |
| bool             | **allow_notify**         | If this is set to true, it isn't possible to add accounts to the _notify\_accounts_ vector.                                                                                                                                                                |
| vector\<name\>     | **authorized\_accounts** | Vector of account names\. Only these accounts can create new presets of this collection, mint assets of this collection and edit the mutable data of presets/ assets of this collection\. |
| vector\<name\>     | **notify\_accounts**     | Vector of account names\. These accounts get notified on the blockchain of any actions related to this collection\. \([More Info](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Notifications)\)                                                       |
| double             | **market_fee**         | 3rd party marketplaces are encouraged to take this fee out of every asset sake of this collection and make it available to the collection's author                                                                                                                                                                |
| vector<uint8\_t> | **serialized\_data**     | [Serialized data](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Serialization#data-serialization) of collection info\. The "collection\_format" in the config table is used for serialization\.                                                                           |

# presets
**(Single Scope: atomicassets)**

| Type             | Name                        | Description                                                                                                           |
|------------------|-----------------------------|-----------------------------------------------------------------------------------------------------------------------|
| uint32\_t        | **id**                          | Unique auto incrementing id                                                                                           |
| name             | **scheme\_name**                | Scheme that is used for data serialization for this preset and any child assets                                       |
| name             | **collection\_name**            | Collection that this preset and any child assets belong to                                                            |
| bool             | **transferable**                | Determines if child assets are transferable                                                                           |
| bool             | **burnable**                    | Determines if child assets are burnable                                                                               |
| vector<uint8\_t> | **max\_supply**                 | Empty vector if there is no max supply\. [Byte Vector](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Integer-as-Byte-Array) encoded maximum amount of child assets that can be minted otherwise\. |
| vector<uint8\_t> | **issued\_supply**              | Empty vector if there is no max supply\. [Byte Vector](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Integer-as-Byte-Array) encoded amount of child assets that have been minted so far\.         |
| vector<uint8\_t> | **immutable\_serialized\_data** | [Serialized data](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Serialization#data-serialization) that can not be changed after creating the preset                                                     |
| vector<uint8\_t> | **mutable\_serialized\_data**   | [Serialized data](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Serialization#data-serialization) that can be changed after creating the preset                                                         |

# assets
**(Scope: \<owner\>)**

| Type             | Name                        | Description                                                         |
|------------------|-----------------------------|---------------------------------------------------------------------|
| uint64\_t        | **id**                          | Unique auto incrementing id \(starting with 2^40\)                  |
| uint32\_t        | **preset\_id**                  | ID of the parent preset                                             |
| name             | **ram\_payer**                  | Account that currently pays for the RAM of this table entry         |
| uint64_t         | **backed\_core\_amount**        | Amount of core tokens that are backed to this asset. Only the amount of the asset is stored, so e.g. for EOS (which has 4 decimal places), 10000 represents 1 EOS \([More Info](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Backing-core-tokens)\) |
| vector<uint8\_t> | **immutable\_serialized\_data** | [Serialized data](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Serialization#data-serialization) that can not be changed after creating the asset    |
| vector<uint8\_t> | **mutable\_serialized\_data**   | [Serialized data](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Serialization#data-serialization) that can be changed after creating the asset        |

# offers
**(Single Scope: atomicassets)**

**Note:** An offer's validity is checked when it is created, but it is not automatically deleted when it becomes invalid (because one of the sides loses ownership of at least one of the items included in the offer).

| Type              | Name                  | Description                                                    |
|-------------------|-----------------------|----------------------------------------------------------------|
| uint64\_t         | **id**                    | Unique auto incrementing id                                    |
| name              | **offer\_sender**         | Account name of the offer sender \(creator\)                   |
| name              | **offer\_recipient**      | Account name of the offer recipient                            |
| vector<uint64\_t> | **sender\_asset\_ids**    | Vector of asset ids that the sender will give to the recipient |
| vector<uint64\_t> | **recipient\_asset\_ids** | Vector of asset ids that the recipient will give to the sender |
| string            | **memo**                  | A memo that can be used to attach messages to trade offers     |

# config
**Singleton**

| Type           | Name               | Description                                                                                                                                |
|----------------|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| uint64\_t      | **asset\_counter**     | ID that the next asset created will have                                                                                                   |
| uint64\_t      | **offer\_counter**     | ID that the next offer created will have                                                                                                   |
| vector<[FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)> | **collection\_format** | Vector of [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)s that are used to serialize collection data\. Each [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format) describes one attribute that can be serialized by this scheme\. |

# tokenconfigs
**Singleton**

This singleton is needed to comply with the tokenconfigs standard: [https://github.com/eosio-standards-wg/tokenconfigs](https://github.com/eosio-standards-wg/tokenconfigs)

| Type           | Name               | Description                                                                                                                                |
|----------------|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| name           | standard           | Name of the standard \(= atomicassets\)                                                                                                    |
| string         | version            | Version of the standard                                                                                                                    |