# Quickstart Guide

Getting started with creating your first assets in the AtomicAssets standard is a slightly more complex task than with other existing asset standards, but it still shouldn't take more than a couple of minutes and it is well worth it. This guide is meant to lead your through the process of getting you started from zero. \
If you want to learn more about the structure of the AtomicAssets standard, you can check out [Structure](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Structure).

## 1. Creating a scheme

Assets and Presets use a custom data serialization, and for that to work, you need a [scheme](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Structure#schemes). A scheme contains a vector of [FORMAT](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Custom-Types#format)s, each of which describes an attribute that your assets will later be able to have.

Use the [createscheme](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#createscheme) action to create a scheme, and include all the attributes that you want your assets to be able to have in the **scheme_format** parameter. You can however still extend the format later using the [extendscheme](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#extendscheme) action.

## 2. Creating a collection

[Collections](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Structure#collections) are meant to group assets together and also handle the permissions for these assets. They also contain a data field that follows a unified scheme, where you can later add things like a description or a website URL. This information then helps 3rd party websites and applications to display more relevant information about your collection.

Since each asset needs to belong to a collection, you should now create one using the [createcol](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Structure#collections) action. Make sure to include the account that you want to create your assets with in the **authorized_accounts** parameter, as only the accounts within this list will be able to create and edit assets. As you can still change everything except the collection_name later, you don't need to worry about the remaining parameters for now.

## 3. Creating a preset

[Presets](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Structure#presets)' main purpose is to save RAM costs by storing data that is duplicate in a lot of similar assets only once. If you for example planned to create a collection of car collectibles, you might decide to create a preset for each car brand, which you then wouldn't have to store in each individual asset anymore.

In cases where you might want to create a lot of different assets that do not share any similar data, it is recommended to create a preset that is not containing any data, and then referencing this empty preset.

You can create a preset using the [createpreset](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#createpreset) action. Make sure to reference the scheme and collection you previously created in this action. On top of the mutable and immutable data, you can also choose if the assets of this preset you be transferable or burnable and you could set a maximum supply of assets that can be created within the preset (0 if you don't want a max supply).

After sending the transaction including the **createpreset** action, check out the transaction in a block explorer like [bloks.io](https://bloks.io/). In the _Traces_ section, you will see a **lognewpreset** action. This action includes the parameter **preset\_id**, which is what you will have to reference when minting an asset belonging to this preset.

## 4. Minting an asset

You can now mint your first asset. Assets are designed to hold as little data as possible. Instead, they reference a preset, where most of the data is stored. Using the [mintasset](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#mintasset) action and the _preset\_id_ that you got from the last step, you can now mint your first asset.