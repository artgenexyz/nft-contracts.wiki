# LimitAmountSaleExtension
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/extensions/LimitAmountSaleExtension.sol)

**Inherits:**
[NFTExtension](/wiki/src/contracts/extensions/base/NFTExtension.sol/contract.NFTExtension.md), Ownable, [SaleControl](/wiki/src/contracts/extensions/base/SaleControl.sol/contract.SaleControl.md)


## State Variables
### price

```solidity
uint256 public price;
```


### maxPerMint

```solidity
uint256 public maxPerMint;
```


### totalMinted

```solidity
uint256 public totalMinted;
```


### maxSupply

```solidity
uint256 public maxSupply;
```


## Functions
### constructor


```solidity
constructor(address _nft, uint256 _price, uint256 _maxPerMint, uint256 _maxSupply) NFTExtension(_nft);
```

### mint


```solidity
function mint(uint256 nTokens) external payable whenSaleStarted;
```

