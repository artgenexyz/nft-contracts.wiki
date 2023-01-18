# ExchangeDomainV1
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/utils/Rarible/ExchangeV1.sol)


## Structs
### Asset

```solidity
struct Asset {
    address token;
    uint256 tokenId;
    AssetType assetType;
}
```

### OrderKey

```solidity
struct OrderKey {
    address owner;
    uint256 salt;
    Asset sellAsset;
    Asset buyAsset;
}
```

### Order

```solidity
struct Order {
    OrderKey key;
    uint256 selling;
    uint256 buying;
    uint256 sellerFee;
}
```

### Sig

```solidity
struct Sig {
    uint8 v;
    bytes32 r;
    bytes32 s;
}
```

## Enums
### AssetType

```solidity
enum AssetType {
    ETH,
    ERC20,
    ERC1155,
    ERC721,
    ERC721Deprecated
}
```

