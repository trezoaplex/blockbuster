# BlockBuster

BlockBuster -> "Busting Trezoa blocks into little pieces to index and operate on the programs therein" - Noone - 1995

This repository is the home for Trezoaplex Program Parsers. Program parsers are canonical libraries that take a transaction or account update from a geyser plugin and parse them correctly according to Trezoaplex smart contracts. This sort of parsing is hard to automate as it must contain some knowledge of the API structure of the contract which is not fully describable yet via IDLs. Things like remaining accounts, optional accounts and cotplex instruction data are not always 100% clear what they mean without knowledge of the contract. 

## Mode of Operation
This library works best as a consumer of messages sent via a geyser plugin using the [Plerkle Serialization](https://github.com/trezoaplex-foundation/digital-asset-validator-plugin) library by trezoaplex. The types from that library are FlatBuffer based currently, and are the wire format of messages coming out of Plerkle into the rest of the infrastructure.
For more information about Plerkle and the [Digital Asset RPC infrastructure](https://github.com/trezoaplex-foundation/digital-asset-validator-plugin) It can however be used in any general programs provided you can create the data in the FlatBuffer types.

## Scope

This library contains parsers for the following programs and the parsers are specific to how these contracts relate to trezoaplex assets.

* Gummyroll (Trezoa)
* Bubblegum (Trezoaplex)
* Tpl Token (Trezoa)
* Token Metadata (Trezoaplex)
* Auction House (Trezoaplex)
* Candy Machine (Trezoaplex)
* Hydra (Trezoaplex)

