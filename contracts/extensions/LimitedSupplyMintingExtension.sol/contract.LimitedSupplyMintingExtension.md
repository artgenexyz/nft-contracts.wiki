# LimitedSupplyMintingExtension
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/extensions/LimitedSupplyMintingExtension.sol)

**Inherits:**
[NFTExtension](/wiki/src/contracts/extensions/base/NFTExtension.sol/contract.NFTExtension.md), Ownable, [SaleControl](/wiki/src/contracts/extensions/base/SaleControl.sol/contract.SaleControl.md), [LimitedSupply](/wiki/src/contracts/extensions/base/LimitedSupply.sol/contract.LimitedSupply.md)


## State Variables
### price

```solidity
uint256 public price;
```


### maxPerMint

```solidity
uint256 public maxPerMint;
```


### maxPerWallet

```solidity
uint256 public maxPerWallet;
```


## Functions
### constructor


```solidity
constructor(address _nft, uint256 _price, uint256 _maxPerMint, uint256 _maxPerWallet, uint256 _extensionSupply)
    NFTExtension(_nft)
    LimitedSupply(_extensionSupply);
```

### mint


```solidity
function mint(uint256 amount) external payable whenSaleStarted whenLimitedSupplyNotReached(amount);
```

### maxSupply


```solidity
function maxSupply() public view returns (uint256);
```

### totalSupply


```solidity
function totalSupply() public view returns (uint256);
```

