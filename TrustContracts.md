### Explanation

**Trust Contracts** is a type of contracts that is associated with a [Business contracts](https://github.com/iolitelabs/wiki/wiki/BusinessContracts) through a [metadata](https://github.com/iolitelabs/wiki/wiki/TrustfulBlockchain#innovations) field in a deployment transaction. It can be absolutely any contract without any restrictions. The only requirement is to correctly create the transaction using new fields **metadata** and **metadataLimit**. If the transaction is signed on to the client side and sent using the method [eth_sendRawTransaction](https://github.com/ethereum/wiki/wiki/JSON-RPC#eth_sendrawtransaction), then the library [ethjs-iolite-signer](https://github.com/iolitelabs/ethjs-iolite-signer) should be used.

### Metadata Format

* ```metadata```: ```ARRAY``` - Array of [rlp-serialized](https://github.com/ethereum/wiki/wiki/RLP) function call to business contract **[address, input]**
  * ```address```: ```DATA``` - 20 Bytes - The address of the Business Contract (responsible for validation)
  * ```input```: ```DATA``` - Hash of the Business Contract method signature and encoded parameters. For details see [Ethereum Contract ABI](https://solidity.readthedocs.io/en/develop/abi-spec.html)
* ```metadataLimit```: ```QUANTITY``` - Integer of the **iLT** provided for the metadata execution by Business Contract

The first step is to form a call to the function of a selected **Business Contract**. For example, take a function from [here](https://github.com/iolitelabs/wiki/wiki/BusinessContracts#business-contract-implementation-requirements).

```solidity
function getInvoice (string memory _text) public view
returns (address _to, uint256 _value)
{
    return (address(this), bytes(_text).length * 0.001 ether);
}
```
Next, get the ABI corresponding to this function.

`abi.json`
```json
[
  {
    "constant": true,
    "inputs": [
      {
        "name": "_text",
        "type": "string"
      }
    ],
    "name": "getInvoice",
    "outputs": [
      {
        "name": "_to",
        "type": "address"
      },
      {
        "name": "_value",
        "type": "uint256"
      }
    ],
    "payable": false,
    "stateMutability": "view",
    "type": "function",
    "signature": "0xf906a440"
  },
  ...
]
```
Go to the code, we also need a [rlp](https://github.com/ethereumjs/rlp) and [web3](https://github.com/ethereum/web3.js/tree/1.0) libraries.

```js
const rlp = require('rlp')
const sign = require('ethjs-iolite-signer').sign
const abi = require('./abi.json')
const Web3 = require('web3')
const web3 = new Web3()

const privateKey = '0x2524ec22c3151e36e3cbe6503c47aa9de6d18d1b6b3548befe9f32c8a03863ec'
const businessAddress = '0x8f9767c5e8fff4be9295f71c8efed26332d19f11'

const encodeFunctionCall = web3.eth.abi.encodeFunctionCall(abi.find(fun => fun.name === 'getInvoice'), ['Hello iOlite'])
console.log(encodeFunctionCall)
// 0xf906a4400000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000c48656c6c6f20694f6c6974650000000000000000000000000000000000000000

const encodedMetadata = '0x' + rlp.encode([businessAddress, encodeFunctionCall]).toString('hex')
console.log(encodedMetadata)
// 0xf87b948f9767c5e8fff4be9295f71c8efed26332d19f11b864f906a4400000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000c48656c6c6f20694f6c6974650000000000000000000000000000000000000000

const signed = sign({
  value: '0x0',
  gas: '0x3D0900',
  gasPrice: '0x4A817C800',
  nonce: '0x01',
  metadata: encodedMetadata,
  metadataLimit: '0x16345785D8A0000' // 0.1 ether
}, privateKey)
console.log(signed)
// 0xf8d9018504a817c800833d0900808080b87df87b948f9767c5e8fff4be9295f71c8efed26332d19f11b864f906a4400000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000c48656c6c6f20694f6c697465000000000000000000000000000000000000000088016345785d8a00001ca0854562cfa17e664e9ed3b0ed41dd0ca8fc6f2c07e5ab8e4f19ff62cb1559743ba03e906e8e6e020dbe11e04e48e2c0076744cd47ccf9b0f6cf5ec689212598f64e
```

Further, to simplify the work, you can use the [iolite-web3](https://github.com/iolitelabs/iolite-web3) wrapper library.