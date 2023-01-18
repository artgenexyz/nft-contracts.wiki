# MintPassExtension
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/extensions/MintPassExtension.sol)

**Inherits:**
[NFTExtension](/wiki/src/contracts/extensions/base/NFTExtension.sol/contract.NFTExtension.md), Ownable, [SaleControl](/wiki/src/contracts/extensions/base/SaleControl.sol/contract.SaleControl.md)


## State Variables
### price

```solidity
uint256 public price;
```


### nRemainingTokens

```solidity
uint256 public nRemainingTokens;
```


### mintPassAddress

```solidity
address public mintPassAddress;
```


### usedTokenIds

```solidity
mapping(uint256 => bool) public usedTokenIds;
```


## Functions
### constructor


```solidity
constructor(address _nft, address _mintPassAddress, uint256 _price, uint256 _maxPerExtension)
    NFTExtension(_nft)
    SaleControl;
```

### updatePrice


```solidity
function updatePrice(uint256 _price) public onlyOwner;
```

### updateMintPassAddress


```solidity
function updateMintPassAddress(address _mintPassAddress) public onlyOwner;
```

### mint


```solidity
function mint(uint256[] memory mintPassTokenIds) public payable whenSaleStarted;
```

