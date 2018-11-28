## Innovations
The concept of **Business Contracts** and **Trust Contracts** is introduced by iOlite designers. This is a built-in mechanism to validate smart contracts. The validation is achieved by using additional fields **metadata** and **metadataLimit** in the transaction object:
```js
params: [{
  "from": "0xe8058b...",
  "to": "0xdd67c5...",
  "gas": "0x76c0",
  "gasPrice": "0x9184e72a000",
  "value": "0x9184e72a",
  "data": "0x60c0604052601660808190527f436f6c7520546563686e6f6c6f67696573204c746...",

  "metadata": "0xf87b948f9767c5e8fff4be9295f71c8efed26332d19f11b864f906a4400000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000c48656c6c6f20694f6c6974650000000000000000000000000000000000000000",
  "metadataLimit": "0xde0b6b3a7640000"
}]
```
For more information about the base fields, see the official JSON-RPC doc [eth_sendTransaction](https://github.com/ethereum/wiki/wiki/JSON-RPC#eth_sendtransaction)
* ```metadata```: ```ARRAY``` - Array of [rlp-serialized](https://github.com/ethereum/wiki/wiki/RLP) function call to business contract **[address, input]**
  * ```address```: ```DATA``` - 20 Bytes - The address of the Business Contract (responsible for validation)
  * ```input```: ```DATA``` - Hash of the Business Contract method signature and encoded parameters. For details see [Ethereum Contract ABI](https://solidity.readthedocs.io/en/develop/abi-spec.html)
* ```metadataLimit```: ```QUANTITY``` - Integer of the **iLT** provided for the metadata execution by Business Contract

### There are also other JSON-RPC objects that have been changed:

**[eth_getTransactionByHash](https://github.com/ethereum/wiki/wiki/JSON-RPC#eth_gettransactionbyhash)**

**Returns**

```Object``` - A transaction object, or ```null``` when no transaction was found:
* ... base fields
* ```isOld```: ```QUANTITY``` either 1 (signed without **metadata** and **metadataLimit** Ethereum transaction) or 0 (iOlite transaction)

**[eth_getTransactionReceipt](https://github.com/ethereum/wiki/wiki/JSON-RPC#eth_gettransactionreceipt)**

**Returns**

```Object``` - A transaction receipt object, or ```null``` when no receipt was found:

* ... base fields
* ```metaLogs```: ```Array``` - Array of **metaLog {to, value}** objects, which this transaction generated. *Note: the current implementation supports only 1 object in the array*
  * ```to```: ```DATA```, 20 Bytes - The address the meta-transaction of Business contract is directed to.
  * ```value```: ```QUANTITY``` - Integer of the value sent with this meta-transaction. **This must be less than the *metadataLimit* otherwise the transaction will be completely rejected**.

Requirements for a **Business Contract** are described [here](https://github.com/iolitelabs/wiki/wiki/BusinessContracts), details of the publication of **Trust Contracts** are [here](https://github.com/iolitelabs/wiki/wiki/TrustContracts).
