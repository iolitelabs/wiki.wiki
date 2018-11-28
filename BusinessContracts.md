### Explanation

The **Business Contract** allows additional control over transactions in the blockchain on top of the basic rules of consensus. In simple words, performing any value transfer, deploying a contract, calling a contract method transaction the **Business Contract** associated with it can influence the result of its execution. The **Business Contract** may charge for this influence from the sender, but no more than specified in the `metadataLimit`. Read more [here](https://github.com/iolitelabs/wiki/wiki/TrustfulBlockchain#innovations). Such a change in consensus will help resolve the issue of introducing the blockchain into everyday life. Behind each **Business Contract** there might be a real legal entity that is responsible for all transactions associated with it. In this way, blacklists, validation contracts, registers, etc. can be implemented.

### Business Contract implementation requirements

A **Business Contract** is a regular contract that is not very different from other contracts. At the moment there is only one strict interface requirement. This must have at least one function that can be called via an additional `metadata` field in the [transaction body](https://github.com/iolitelabs/wiki/wiki/TrustfulBlockchain#innovations). It is important to keep the correct signature, specifically the type of the return value. It must be **(address, uint256)** where first parameter (address) is the address to which additional value should be transferred from the sender and second parameter (uint256) is the value for the transfer which should not exceed the `metadataLimit` otherwise the whole transaction will be returned **without spending these funds**

```solidity
function getInvoice (string memory _text) public view
returns (address, uint256)
{
    return (address(this), bytes(_text).length * 0.001 ether);
}
```
**Notice: When you designing a Business Contract, keep in mind that the functions sent in the `metadata` field are executed in the _read-only EVM instance_ and do not change the state of the contract!**

### Example
Subscription Business Contract. Customers who have paid in advance receive cheaper service. This contract is minimized to demonstrate the function `getInvoice` and does not contain a greater logical load.

```solidity
pragma solidity ^0.5.0;

contract SubscriptionBusiness {
    mapping (address => uint256) public subscribers;

    function () external payable {
        subscribers[msg.sender] += msg.value;
    }

    function getInvoice () public view
    returns (address, uint256)
    {
        if (subscribers[msg.sender] >= 1 ether) {
            return (address(this), 0.1 ether);
        } 
        return (address(this), 0.2 ether);
    }
}
```