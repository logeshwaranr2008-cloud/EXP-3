# Aim:
To develop a smart contract that tracks the supply chain of luxury goods, ensuring authenticity.
# Algorithm:
The manufacturer records product creation details on-chain.


The product moves through different supply chain checkpoints.


The ownership of the product can be transferred securely.


Buyers can verify the product’s authenticity.

### Developed By:LOGESHWARAN R
### Reg NO: 212225040205

# Program:
```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract LuxurySupplyChain {
    struct Product {
        string name;
        address currentOwner;
        bool verified;
    }

    mapping(uint256 => Product) public products;

    event ProductRegistered(uint256 productId, string name);
    event OwnershipTransferred(uint256 productId, address newOwner);

    function registerProduct(uint256 productId, string memory name) public {
        require(products[productId].currentOwner == address(0), "Product already registered");
        products[productId] = Product(name, msg.sender, true);
        emit ProductRegistered(productId, name);
    }

    function transferOwnership(uint256 productId, address newOwner) public {
        require(products[productId].currentOwner == msg.sender, "Not the owner");
        products[productId].currentOwner = newOwner;
        emit OwnershipTransferred(productId, newOwner);
    }

    function verifyProduct(uint256 productId) public view returns (string memory, address, bool) {
        Product memory p = products[productId];
        return (p.name, p.currentOwner, p.verified);
    }
}
```
# Expected Output:
## A luxury good (e.g., a Rolex watch) is registered on-chain:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7a73cad3-da3d-4412-b67a-9d64c6e0af60" />

## Ownership is transferred at every checkpoint:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/caf0dbd3-5142-4a53-8ac3-cb17b7c56750" />

## Buyers can check the authenticity before purchasing:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/94564da5-e422-4056-beed-3e67be2f5734" />

# High-Level Overview:
Helps prevent counterfeit luxury goods.


Teaches real-world supply chain use cases.

# RESULT : 

Thus, the smart contract that tracks the supply chain of luxury goods is successfully implemented and the output is verified.
