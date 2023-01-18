# LimitedSupply
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/extensions/base/LimitedSupply.sol)

**Inherits:**
[INFTExtension](/wiki/src/contracts/interfaces/INFTExtension.sol/contract.INFTExtension.md)


## State Variables
### totalMinted

```solidity
uint256 private totalMinted;
```


### extensionSupply

```solidity
uint256 public immutable extensionSupply;
```


## Functions
### constructor


```solidity
constructor(uint256 _extensionSupply);
```

### whenLimitedSupplyNotReached


```solidity
modifier whenLimitedSupplyNotReached(uint256 amount);
```

