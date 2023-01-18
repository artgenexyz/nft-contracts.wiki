# BurnNFT
[Git Source](https://github.com/buildship-dev/nft-contracts/blob/fd1c33a9dbefe42158dfc60d10c0afde05c713aa/contracts/experiments/BurnNFT.sol)

**Inherits:**
ERC721, ERC721Enumerable, IERC721Receiver, Ownable


## State Variables
### maxSupply

```solidity
uint256 public constant maxSupply = 10000;
```


### _price

```solidity
uint256 private _price = 0.03 ether;
```


### _reserved

```solidity
uint256 private _reserved = 250;
```


### PROVENANCE_HASH

```solidity
string public PROVENANCE_HASH = "";
```


### startingIndex

```solidity
uint256 public startingIndex;
```


### _saleStarted

```solidity
bool private _saleStarted;
```


## Functions
### constructor


```solidity
constructor() ERC721("HoldersClub", "HODL");
```

### _baseURI


```solidity
function _baseURI() internal pure override returns (string memory);
```

### contractURI


```solidity
function contractURI() public pure returns (string memory);
```

### _beforeTokenTransfer


```solidity
function _beforeTokenTransfer(address from, address to, uint256 tokenId) internal override(ERC721, ERC721Enumerable);
```

### supportsInterface


```solidity
function supportsInterface(bytes4 interfaceId) public view override(ERC721, ERC721Enumerable) returns (bool);
```

### onERC721Received


```solidity
function onERC721Received(address, address, uint256, bytes calldata)
    external
    pure
    override(IERC721Receiver)
    returns (bytes4);
```

### whenSaleStarted


```solidity
modifier whenSaleStarted();
```

### flipSaleStarted


```solidity
function flipSaleStarted() external onlyOwner;
```

### saleStarted


```solidity
function saleStarted() public view returns (bool);
```

### setPrice


```solidity
function setPrice(uint256 _newPrice) external onlyOwner;
```

### getPrice


```solidity
function getPrice() public view returns (uint256);
```

### getReservedLeft


```solidity
function getReservedLeft() public view returns (uint256);
```

### setProvenanceHash


```solidity
function setProvenanceHash(string memory provenanceHash) public onlyOwner;
```

### walletOfOwner


```solidity
function walletOfOwner(address _owner) public view returns (uint256[] memory);
```

### claimReserved


```solidity
function claimReserved(uint256 _number, address _receiver) external onlyOwner;
```

### setStartingIndex


```solidity
function setStartingIndex() public;
```

### withdraw


```solidity
function withdraw() public onlyOwner;
```

### withdraw


```solidity
function withdraw(ERC721 token, uint256 tokenId) public onlyOwner;
```

### burnAndMintOne


```solidity
function burnAndMintOne(ERC721 token, uint256 tokenId) external payable whenSaleStarted;
```

### burnAndMintAll


```solidity
function burnAndMintAll(ERC721Enumerable token) external payable whenSaleStarted;
```

