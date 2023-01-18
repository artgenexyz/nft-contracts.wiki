# OperatorFiltererUpgradeable
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/utils/operator-filterer/upgradable/OperatorFiltererUpgradeable.sol)

**Inherits:**
Initializable


## State Variables
### isOpenSeaTransferFilterEnabled

```solidity
bool public isOpenSeaTransferFilterEnabled = true;
```


### operatorFilterRegistry

```solidity
IOperatorFilterRegistry constant operatorFilterRegistry =
    IOperatorFilterRegistry(0x000000000000AAeB6D7670E522A718067333cd4E);
```


## Functions
### __OperatorFilterer_init


```solidity
function __OperatorFilterer_init(address subscriptionOrRegistrantToCopy, bool subscribe) internal onlyInitializing;
```

### onlyAllowedOperator


```solidity
modifier onlyAllowedOperator(address from) virtual;
```

## Errors
### OperatorNotAllowed

```solidity
error OperatorNotAllowed(address operator);
```

