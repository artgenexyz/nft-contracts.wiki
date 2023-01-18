# Base64
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/utils/Base64.sol)

**Author:**
Brecht Devos <brecht@loopring.org>

[MIT License]

Provides a function for encoding some bytes in base64


## State Variables
### TABLE

```solidity
bytes internal constant TABLE = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/";
```


## Functions
### encode

Encodes some bytes to the base64 representation


```solidity
function encode(bytes memory data) internal pure returns (string memory);
```

