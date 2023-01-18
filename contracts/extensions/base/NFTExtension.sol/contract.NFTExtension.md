# NFTExtension
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/extensions/base/NFTExtension.sol)

**Inherits:**
[INFTExtension](/wiki/src/contracts/interfaces/INFTExtension.sol/contract.INFTExtension.md), ERC165


## State Variables
### nft

```solidity
IERC721Community public immutable nft;
```


## Functions
### constructor


```solidity
constructor(address _nft);
```

### beforeMint


```solidity
function beforeMint() internal view;
```

### supportsInterface


```solidity
function supportsInterface(bytes4 interfaceId) public view virtual override(IERC165, ERC165) returns (bool);
```

