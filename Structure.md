# Structure

AtomicAssets has **Schemes**, **Collections**, **Presets** and **Assets**, which all serve different purposes and often reference each other. It is important to understand how these work to properly understand the AtomicAssets standard.


## Schemes

Schemes are used to define a data structure. They have nothing more a unique name that is used to reference them, a vector of [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)s, each is a tuple of a unique name and a type, describing an attribute that the data structure has, and an author, who can extend the scheme by adding more [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)s.

Schemes are not exclusive. Anyone can use a scheme, regardless if he is the author of that scheme or not. Because of the way [data serialization](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Serialization) works, scheme authors can only extend schemes but not alter the existing format. Therefore, it is safe to use schemes by untrusted authors. However, only by creating an own scheme will a user be able to later extend this scheme if needed.

Schemes are meant to be used for serialization. They are not meant to be displayed for end-users.


## Collections

Collections group assets and presets together and manage the permissions for those. They also have a data field that follow a unified scheme meant specifically for collection infos.

In order to create presets and assets, it is necessary to create a collection and to add one or more accounts to the _authorized\_accounts_ list, as only the accounts in this list are authorized to create assets and presets of this collection.

Next to handling the permissions, collections are used to provide additional information to end-users. End-users are meant to see which collection an asset belongs to and the serialized collection data is meant to contain information like a name, description and a website URL. Applications, especially exchanges, will likely also offer functionality to filter assets by their collection.


## Presets

Presets' main purpose is to save RAM costs by storing data that is duplicate in a lot of similar assets only once. It is however also possible to define a _max\_supply_ within a preset, in which case it could be used to group together assets with provable scarcity.

Each preset references a scheme, which will be used to serialization of both the preset's and its child assets' data. It also references a collection that both the preset and its child assets belong to.

Presets also have a _transferable_ and a _burnable_ field that determines whether it will be possible to transfer/ burn its child assets.

In cases where you might want to create a lot of different assets that do not share any similar data, it is recommended to create a preset that is not containing any data, and then referencing this empty preset. This will still save RAM for each asset created, because instead of storing an 8 byte scheme name and an 8 byte collection name, only a single 4 byte preset id is stored.


## Assets

Assets are the core of the AtomicAssets standard. They do not reference a scheme or a collection directly. Instead, they reference a preset and inherit the scheme and collection from that. To find out how they inherit a preset's data, check out [Data Precendence](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Data-Precedence).