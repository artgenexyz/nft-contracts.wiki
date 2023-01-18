# PublicSaleExtension
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/extensions/PublicSaleExtension.sol)

**Inherits:**
[NFTExtension](/wiki/src/contracts/extensions/base/NFTExtension.sol/contract.NFTExtension.md), Ownable, Pausable


## State Variables
### price

```solidity
uint256 public price;
```


### maxPerMint

```solidity
uint256 public maxPerMint;
```


## Functions
### constructor


```solidity
constructor(address _nft, uint256 _price, uint256 _maxPerMint) NFTExtension(_nft);
```

### mint


```solidity
function mint(uint256 nTokens) external payable whenNotPaused;
```

### flipSaleStarted


```solidity
function flipSaleStarted() public onlyOwner;
```

