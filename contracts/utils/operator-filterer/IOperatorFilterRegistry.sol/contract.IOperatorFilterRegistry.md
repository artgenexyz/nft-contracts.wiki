# IOperatorFilterRegistry
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/utils/operator-filterer/IOperatorFilterRegistry.sol)


## Functions
### isOperatorAllowed


```solidity
function isOperatorAllowed(address registrant, address operator) external view returns (bool);
```

### register


```solidity
function register(address registrant) external;
```

### registerAndSubscribe


```solidity
function registerAndSubscribe(address registrant, address subscription) external;
```

### registerAndCopyEntries


```solidity
function registerAndCopyEntries(address registrant, address registrantToCopy) external;
```

### updateOperator


```solidity
function updateOperator(address registrant, address operator, bool filtered) external;
```

### updateOperators


```solidity
function updateOperators(address registrant, address[] calldata operators, bool filtered) external;
```

### updateCodeHash


```solidity
function updateCodeHash(address registrant, bytes32 codehash, bool filtered) external;
```

### updateCodeHashes


```solidity
function updateCodeHashes(address registrant, bytes32[] calldata codeHashes, bool filtered) external;
```

### subscribe


```solidity
function subscribe(address registrant, address registrantToSubscribe) external;
```

### unsubscribe


```solidity
function unsubscribe(address registrant, bool copyExistingEntries) external;
```

### subscriptionOf


```solidity
function subscriptionOf(address addr) external returns (address registrant);
```

### subscribers


```solidity
function subscribers(address registrant) external returns (address[] memory);
```

### subscriberAt


```solidity
function subscriberAt(address registrant, uint256 index) external returns (address);
```

### copyEntriesOf


```solidity
function copyEntriesOf(address registrant, address registrantToCopy) external;
```

### isOperatorFiltered


```solidity
function isOperatorFiltered(address registrant, address operator) external returns (bool);
```

### isCodeHashOfFiltered


```solidity
function isCodeHashOfFiltered(address registrant, address operatorWithCode) external returns (bool);
```

### isCodeHashFiltered


```solidity
function isCodeHashFiltered(address registrant, bytes32 codeHash) external returns (bool);
```

### filteredOperators


```solidity
function filteredOperators(address addr) external returns (address[] memory);
```

### filteredCodeHashes


```solidity
function filteredCodeHashes(address addr) external returns (bytes32[] memory);
```

### filteredOperatorAt


```solidity
function filteredOperatorAt(address registrant, uint256 index) external returns (address);
```

### filteredCodeHashAt


```solidity
function filteredCodeHashAt(address registrant, uint256 index) external returns (bytes32);
```

### isRegistered


```solidity
function isRegistered(address addr) external returns (bool);
```

### codeHashOf


```solidity
function codeHashOf(address addr) external returns (bytes32);
```

### unregister


```solidity
function unregister(address addr) external;
```

