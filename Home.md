Welcome to the SandboxConsensys wiki!

**Objective:**

This projects aim is to find the contract deployment Transaction i.e script using web3.py library should interpret Block Hash and Transaction Hash when the contract is initially deployed.

**Requirements:**

* The contract is network agnostic, which means script should be able to execute and find info in all the given environments., say testnet/ganache, Rinkeby, Ropsten, Mainnet.
* Script should be of the format $python contractTxnfinderXXX.py <address> --host <network>
* Output should be Block Hash & TransactionHash
* Network should use Infura - third party ethereum node which provides endpoints for registered user to work on eth environments.
For example:
inputs:
- contract address
- web3 host domain (https://mainnet.infura.io/<API_SECRET>)

outputs:
- Block Hash
- Transaction Hash

Below is an example test case.

> python main.py 0xcontract_address_here --host https://mainnet.infura.io/<API_SECRET>

Block: 0xblock_from_which_contract_was_deployed
Transaction: 0xtransaction_with_which_contract_was deployed

**Solution No:1 - Filter Event Logs**

* Fire event "Contract Deployed" in Constructor of contract.
* Run filter with contract address, fromBlock:0, event_signature_hash.
* Extract TransactionHash and BlockHash to form the resultant output.

Files Used : sandBox.sol, ContractDeploymentTxnFinder.py

Tools used: Remix, Metamask, Ganache,Infura

Steps taken:
Write code in Remix and deploy it in ganache(local web3provider)
Write Python script and run against local.
When local testing is successful, deploy the contract in Rinkeby, Ropsten and test it respectively.

Sandbox.sol is deployed as follows:
[https://rinkeby.etherscan.io/tx/0x794cc42c1f6451471eabc0ec0a2eaf182208b6650d4d8d987c1cf6dbfb0bd557](https://rinkeby.etherscan.io/tx/0x794cc42c1f6451471eabc0ec0a2eaf182208b6650d4d8d987c1cf6dbfb0bd557)
[https://ropsten.etherscan.io/tx/0x183ab4ce7a1d62d4c43f5ce5c89bf70d72771ad6f4f7b275a1903ef6b0f877b1](https://ropsten.etherscan.io/tx/0x183ab4ce7a1d62d4c43f5ce5c89bf70d72771ad6f4f7b275a1903ef6b0f877b1)

Result:

 






