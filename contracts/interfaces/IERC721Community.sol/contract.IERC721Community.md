# IERC721Community
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/interfaces/IERC721Community.sol)


## Functions
### saleStarted


```solidity
function saleStarted() external view returns (bool);
```

### isExtensionAdded


```solidity
function isExtensionAdded(address extension) external view returns (bool);
```

### data

Extra information stored for each tokenId. Optional, provided on mint


```solidity
function data(uint256 tokenId) external view returns (bytes32);
```

### mintExternal

Mint from NFTExtension contract. Optionally provide data parameter.


```solidity
function mintExternal(uint256 amount, address to, bytes32 data) external payable;
```

### addExtension


```solidity
function addExtension(address extension) external;
```

### revokeExtension


```solidity
function revokeExtension(address extension) external;
```

### withdraw


```solidity
function withdraw() external;
```

### royaltyInfo

Recommended royalty for tokenId sale.


```solidity
function royaltyInfo(uint256 tokenId, uint256 salePrice)
    external
    view
    returns (address receiver, uint256 royaltyAmount);
```

### setRoyaltyReceiver


```solidity
function setRoyaltyReceiver(address receiver) external;
```

### setRoyaltyFee


```solidity
function setRoyaltyFee(uint256 fee) external;
```

