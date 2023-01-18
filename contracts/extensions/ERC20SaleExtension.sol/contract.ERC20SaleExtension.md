# ERC20SaleExtension
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/extensions/ERC20SaleExtension.sol)

**Inherits:**
[NFTExtension](/wiki/src/contracts/extensions/base/NFTExtension.sol/contract.NFTExtension.md), Ownable


## State Variables
### currency

```solidity
IERC20 public currency;
```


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
constructor(address _nft, address _currencyAddress, uint256 _price, uint256 _maxPerMint) NFTExtension(_nft);
```

### mint


```solidity
function mint(uint256 nTokens) external;
```

### changeCurrency


```solidity
function changeCurrency(address _newCurrency, uint256 _newPrice) external onlyOwner;
```

## Events
### currencyChanged

```solidity
event currencyChanged(address indexed newCurrency, uint256 newPrice);
```

