# OperatorRole
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/utils/Rarible/ExchangeV1.sol)

**Inherits:**
Context


## State Variables
### _operators

```solidity
Roles.Role private _operators;
```


## Functions
### constructor


```solidity
constructor();
```

### onlyOperator


```solidity
modifier onlyOperator();
```

### isOperator


```solidity
function isOperator(address account) public view returns (bool);
```

### _addOperator


```solidity
function _addOperator(address account) internal;
```

### _removeOperator


```solidity
function _removeOperator(address account) internal;
```

## Events
### OperatorAdded

```solidity
event OperatorAdded(address indexed account);
```

### OperatorRemoved

```solidity
event OperatorRemoved(address indexed account);
```

