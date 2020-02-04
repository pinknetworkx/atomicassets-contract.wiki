# Notifications

AtomicAssets allows you to receive on-chain notifications for all actions related to a collection by adding the accounts that should receive these notifications to the _notify\_accounts_ list of a collection. This allows smart contracts to react to things like asset transfers and burns and is especially useful for applications that associate some functionalities to the ownership of assets.

The notifications are implemented using the **_require\_recipient()_** function. Therefore, unlike with deferred transactions, smart contracts are **100% guaranteed** to receive notifications. This also means that the notified accounts could make any actions throw. We believe that this is not an inherently bad thing, however it means that **collection authors should be careful only to add trusted accounts to the _notify\_accounts_ list.**

# How to receive notifications

Notifications are handled on a per collection basis. Any account within the _notify\_accounts_ value within a [collections table](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#collections) entry will receive notifications for this collection.

Accounts can be added and removed from the list using the [addnotifyacc](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Tables#collections) and [remnotifyacc](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#remnotifyacc) actions.

# Which actions are you notified of

The **log** actions are not called directly from the outside, but are called inline by the _atomicassets_ contract when their respective original actions are called. They contain more information in their parameters than the respective original action.

## logtransfer

```c++
ACTION logtransfer(
  name collection_name,
  name from,
  name to,
  vector<uint64_t> asset_ids,
  string memo,
  name scope_payer
);
```

**logtransfer** is called when a transfer action (including accepted offers) transfers at least one item of the subscribed collection. The _asset\_ids_ vector **only includes the assets of the subsribed collection**.

## logmint

```c++
ACTION logmint(
  name minter,
  uint64_t asset_id,
  uint32_t preset_id,
  name new_owner
);
```

## burnasset

```c++
ACTION burnasset(
  name owner,
  uint64_t asset_id
);
```

## logbackasset

```c++
ACTION logbackasset(
  name owner,
  uint64_t asset_id,
  asset back_quantity;
);
```

## setassetdata

```c++
ACTION setassetdata(
  name editor,
  uint64_t asset_id,
  name new_owner
);
```

## lognewpreset

```c++
ACTION lognewpreset(
  uint32_t preset_id;
  name authorized_creator,
  name scheme_name,
  name collection_name,
  bool transferable,
  bool burnable,
  uint64_t max_supply,
  ATTRIBUTE_MAP immutable_data,
  ATTRIBUTE_MAP mutable_data
);
```

## setpredata

```c++
ACTION setpredata(
  name authorized_editor,
  uint32_t preset_id,
  ATTRIBUTE_MAP new_mutable_data
);
```