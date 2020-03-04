# Backing Tokens

AtomicAssets allows anyone to back assets with tokens. A blockchain's core token is supported by default (e.g. WAX / LNX / EOS), but support for more tokens can be added without breaking changes. This will indefinitely link the tokens to the asset, and they can only be freed by burning the asset itself. This also means that unburnable assets cannot be backed.

By backing an asset, it is given an intrinsic minimum value, because users know that they could always burn their asset to receive the backed core tokens.

## How to back an asset

When backing an asset for the first time with a certain token, you first need to call the [backsymbol action](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#backsymbol) to add a zero value asset to the _backed\_tokens_ vector of the asset. This has to do with the way RAM costs work.

After that, you need to transfer the core token to the **atomicassets** account with a memo of the following format:

`back_asset <asset owner> <asset id>`

So if you for example wanted to back **20 EOS** to the asset with the id **1024**, owned by **tom**, you need to transfer **_20 EOS_** to the account **_atomicassets_** with the memo "**_back\_asset tom 1024_**".

If the memo has an invalid format or the owner/ asset id combination does not exist, the contract will throw an exception and will therefore prevent the tokens from being transferred.

## Checking how much an asset is backed with

In the [assets table](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#assets), there is a field called _**backed_tokens**_, which can be checked for every asset.

## Freeing the backed tokens

The only way to free the backed core tokens is to burn the asset that the core tokens are backed to. This can be done using the [burnasset action](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#burnasset). The backed core tokens are then transferred to the owner of the asset.