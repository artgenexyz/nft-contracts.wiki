# ERC721Community
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/ERC721Community.sol)

**Inherits:**
Proxy


## State Variables
### proxyImplementation

```solidity
address internal constant proxyImplementation = 0xf3E07A5cBDFE6a257A7caa4Fcb3187A1C2Ec6a2E;
```


### START_FROM_ONE

```solidity
StartFromTokenIdOne internal constant START_FROM_ONE = StartFromTokenIdOne.wrap(true);
```


### START_FROM_ZERO

```solidity
StartFromTokenIdOne internal constant START_FROM_ZERO = StartFromTokenIdOne.wrap(false);
```


## Functions
### constructor


```solidity
constructor(
    string memory name,
    string memory symbol,
    uint256 maxSupply,
    uint256 nReserved,
    StartFromTokenIdOne startAtOne,
    string memory uri,
    MintConfig memory configValues
);
```

### implementation


```solidity
function implementation() public pure returns (address);
```

### _implementation


```solidity
function _implementation() internal pure override returns (address);
```

