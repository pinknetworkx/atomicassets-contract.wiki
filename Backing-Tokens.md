# Backing Tokens

AtomicAssets allows anyone to back assets with tokens. The supported tokens for this are defined in the [config](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#config)'s _supported\_tokens_ field. This will indefinitely link the tokens to the asset, and they can only be freed by burning the asset itself. This also means that non-burnable assets cannot be backed.

By backing an asset, it is given an intrinsic minimum value, because users know that they could always burn their asset to receive the backed core tokens.

## How to back an asset

Backing an asset follows the deposit-spend pattern. Therefore you first need to deposit the tokens you want to use to back an asset before actually backing an asset.

To deposit tokens, first the [announcedepo](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#announcedepo) action needs to be called to initialize the balance table. After that, the tokens that should be deposited need to be transferred to the AtomicAssets smart contract account with the memo `deposit`. This will add the token's to the depositors [balances](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#balances) table. Any unspent tokens can also be withdrawn again using the [withdraw](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#withdraw) action.

After depositing a sufficient quantity of tokens, assets can be backed using the [backasset](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#backasset) action. Note that by backing an asset, you also have to pay for the full RAM cost of that asset.

## Checking how much an asset is backed with

In the [assets table](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#assets), there is a field called _**backed_tokens**_, which can be checked for every asset.

## Freeing the backed tokens

The only way to free the backed core tokens is to burn the asset that the core tokens are backed to. This can be done using the [burnasset action](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#burnasset). The backed core tokens are then transferred to the owner of the asset.