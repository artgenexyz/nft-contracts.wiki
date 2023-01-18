# NextShufflerLazyInit
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/utils/NextShufflerLazyInit.sol)

**Inherits:**
[NextShuffler](/wiki/src/contracts/utils/NextShuffler.sol/contract.NextShuffler.md)


## State Variables
### _nextShufflerSourceStore

```solidity
uint256[2] private _nextShufflerSourceStore;
```


### _isRandomnessSourceSet

```solidity
bool private _isRandomnessSourceSet;
```


## Functions
### constructor


```solidity
constructor() NextShuffler(0);
```

### isNumToShuffleSet


```solidity
function isNumToShuffleSet() public view returns (bool);
```

### isRandomnessSourceSet


```solidity
function isRandomnessSourceSet() internal view returns (bool);
```

### _setNumToShuffle


```solidity
function _setNumToShuffle(uint256 _num) internal;
```

### _setRandomnessSource


```solidity
function _setRandomnessSource(bytes32 seed) internal;
```

### _load


```solidity
function _load() internal view returns (PRNG.Source);
```

### _store


```solidity
function _store(PRNG.Source _src) internal;
```

