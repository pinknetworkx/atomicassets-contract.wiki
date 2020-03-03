# Structure

AtomicAssets has **Collections**, **Schemes**, **Presets** and **Assets**, which all serve different purposes and often reference each other. It is important to understand how these work to properly understand the AtomicAssets standard.


## Collections
### Collections = Dapps _(e.g. Pokemon GO)_

Collections group assets, schemes and presets together and manage the permissions for those. They also have a data field that follow a unified scheme meant specifically for collection infos.

In order to create schemes and then presets and assets, it is necessary to create a collection and to add one or more accounts to the _authorized\_accounts_ list, as only the accounts in this list are authorized to create assets and presets of this collection.

Next to handling the permissions, collections are used to provide additional information to end-users. End-users are meant to see which collection an asset belongs to and the serialized collection data is meant to contain information like a name, description and a website URL. Applications, especially exchanges, will likely also offer functionality to filter assets by their collection.


## Schemes
### Schemes = Asset Types, _(e.g. Pokemon / Pokeballs / Berries)_

Schemes are used to define a data structure. They have nothing more a unique name that is used to reference them and a vector of [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)s, each is a tuple of a unique name and a type, describing an attribute that the data structure has.

Schemes belong to a collection, and the collection's author can later extend the scheme by adding more [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)s, but it is impossible to remove existing [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)s.

When later creating assets that belong to this scheme, it will not be necessary to use all of the attributes defined in the scheme's _format_. However, attributes that are not set will be displayed as _null_ values by the official AtomicAssets API.

It makes sense for 3rd party sites and their users to group assets by the schemes they use, because all assets that use the same scheme are thought the be the same "kind" of asset.


## Presets
### Presets = The same kind of assets _(e.g. all Pikachus)_

**Presets are optional.**

Presets' main purpose is to save RAM costs by storing data that is duplicate in a lot of similar assets only once. It is however also possible to define a _max\_supply_ within a preset, in which case it could be used to group together assets with provable scarcity.

Just like assets, presets also reference a scheme, which will be used to serialize the preset's data.

Presets also have a _transferable_ and a _burnable_ field that determines whether it will be possible to transfer/ burn its child assets.


## Assets
### Assets = The actual asset _(e.g. my Pikachu that is level 23 and learned Thunderbolt)_

Assets are the core of the AtomicAssets standard. They reference a scheme that is used to serialize the asset's data as well as a collection that they belong to.

They can also optionally reference a preset, in which case the serialized data of the preset will be treated as if it also was part of the asset's data. To find out how they inherit a preset's data, check out [Data Precendence](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Data-Precedence).