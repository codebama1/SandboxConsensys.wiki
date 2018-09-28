Welcome to the SandboxConsensys wiki!

**Objective:**

This projects aim is to find the contract deployment Transaction i.e script using web3.py library should interpret Block Hash and Transaction Hash when the contract is initially deployed.The contract is network agnostic, which means script should be able to execute and find info in all the given environments., say testnet/ganache, Rinkeby, Ropsten, Mainnet.

**Requirements:**

The prompt is: Write a python CLI that uses the web3.py module to find the hashes of the block and transaction from which a contract address was deployed. For your web3 host, please sign up for https://infura.io/ to get an API key.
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
***
**Solution No:1-0 - Search BlockChain History(Multi-Threaded Search - FAST)**

Implementing below solution in single threaded model is time consuming, as it has to search entire blockchain history one by one. Use Asyncio.py library to improve search speed by spawning multiple tasks and execute it within ThreadPoolExecutor. This is much faster with below logic.

**Files : AsyncFindContractTxn.py (faster multi threaded way), AsyncFindContractDeploymentFromBCHistory.py(another multithread flavor - but still slow), sandBox.sol**

Finding: I guess theres limitation on CPU Process, so couldn't find exact time when results can be computed.

**Solution No:1-1 - Search BlockChain History(Single-Threaded Search - slow)**

The psudocode for the solution is as follows:
1. Search for all transactions from 0 to LatestBlock
2. Get transactions in each block and loop through transactions one by one.
3. Get transaction receipt in each transaction and check whether its deployment transaction ['to' = '0x0'] and if so, get contract address.
4. If given contract address matched input address, hurray we found the deployed transaction.

**Files : FinsContractInitializationFromBCHistory.py, sandBox.sol**

**sandBox.sol** - Simple contract allowing paid users to commit code in repository
**FinsContractInitializationFromBCHistory.py** - Script using Web3.py to scan entire history of Blockchain and locate given contract deployment information.

Steps taken:
Write code in Remix and deploy it in ganache(local web3provider)
Write Python script and run against local.
When local testing is successful, deploy the contract in Rinkeby, Ropsten and test it respectively.

Sandbox.sol is deployed here as follows:
[https://rinkeby.etherscan.io/tx/0x794cc42c1f6451471eabc0ec0a2eaf182208b6650d4d8d987c1cf6dbfb0bd557](https://rinkeby.etherscan.io/tx/0x794cc42c1f6451471eabc0ec0a2eaf182208b6650d4d8d987c1cf6dbfb0bd557)
[https://ropsten.etherscan.io/tx/0x183ab4ce7a1d62d4c43f5ce5c89bf70d72771ad6f4f7b275a1903ef6b0f877b1](https://ropsten.etherscan.io/tx/0x183ab4ce7a1d62d4c43f5ce5c89bf70d72771ad6f4f7b275a1903ef6b0f877b1)

**Result:**

***
$ python3 FinsContractInitializationFromBCHistory.py 0x8cdaf0cd259887258bc13a92c0a6da92698644c0 --host http://127.0.0.1:7545

BlockHash : 0xfb7cc402598c98140eeee96bcaf2a7ff201859198d4d2f19d9a6176126f7fe95

TransactionHash : 0x8fea20fe4b62dc4e7b33966e6dbc3c8b44536f54aaeab318792b03c0f06c7401

22:27 ~/Documents/BlockChain/sandbox
 
$ python3 FinsContractInitializationFromBCHistory.py 0xc2150243712de04c6452c3487395cc6e4b08e0dd --host https://rinkeby.infura.io/93f6d417e6f541258a73bd3521a85cd5

Since Rinkeby is POA, scanning entire blockchain history sort of throws some error

22:27 ~/Documents/BlockChain/sandbox
 
$ python3 FinsContractInitializationFromBCHistory.py 0xc2150243712de04c6452c3487395cc6e4b08e0dd --host https://ropsten.infura.io/93f6d417e6f541258a73bd3521a85cd5

BlockHash : 0x572c1ae6a179369d02b53994c59f4451580c8c212b7fa61b8e7f251a66dc2b6b

TransactionHash : 0x183ab4ce7a1d62d4c43f5ce5c89bf70d72771ad6f4f7b275a1903ef6b0f877b1
 

***
**Solution No:2 - Filter Event Logs**

* Fire event "Contract Deployed" in Constructor of contract.
* Run filter with contract address, fromBlock:0, event_signature_hash.
* Extract TransactionHash and BlockHash to form the resultant output.
* Tools used: Remix, Metamask, Ganache,Infura

**Files : sandBox.sol, ContractDeploymentTxnFinder.py**

**sandBox.sol** - Simple contract allowing paid users to commit code in repository
**ContractDeploymentTxnFinder.py** - Script using Web3.py to filter event logs based on contract deployment events and address. 

Steps taken:
Write code in Remix and deploy it in ganache(local web3provider)
Write Python script and run against local.
When local testing is successful, deploy the contract in Rinkeby, Ropsten and test it respectively.

Sandbox.sol is deployed here as follows:
[https://rinkeby.etherscan.io/tx/0x794cc42c1f6451471eabc0ec0a2eaf182208b6650d4d8d987c1cf6dbfb0bd557](https://rinkeby.etherscan.io/tx/0x794cc42c1f6451471eabc0ec0a2eaf182208b6650d4d8d987c1cf6dbfb0bd557)
[https://ropsten.etherscan.io/tx/0x183ab4ce7a1d62d4c43f5ce5c89bf70d72771ad6f4f7b275a1903ef6b0f877b1](https://ropsten.etherscan.io/tx/0x183ab4ce7a1d62d4c43f5ce5c89bf70d72771ad6f4f7b275a1903ef6b0f877b1)

**Result:**

***
$ python3 ContractDeploymentTxnFinder.py 0x8cdaf0cd259887258bc13a92c0a6da92698644c0 --host http://127.0.0.1:7545

BlockHash : 0xfb7cc402598c98140eeee96bcaf2a7ff201859198d4d2f19d9a6176126f7fe95

TransactionHash : 0x8fea20fe4b62dc4e7b33966e6dbc3c8b44536f54aaeab318792b03c0f06c7401

22:27 ~/Documents/BlockChain/sandbox
 
$ python3 ContractDeploymentTxnFinder.py 0xc2150243712de04c6452c3487395cc6e4b08e0dd --host https://rinkeby.infura.io/93f6d417e6f541258a73bd3521a85cd5

BlockHash : 0x2da455ae968bb12f71d044668043cec11aca90da6d7255bb966befebb19ec28a

TransactionHash : 0x794cc42c1f6451471eabc0ec0a2eaf182208b6650d4d8d987c1cf6dbfb0bd557

22:27 ~/Documents/BlockChain/sandbox
 
$ python3 ContractDeploymentTxnFinder.py 0xc2150243712de04c6452c3487395cc6e4b08e0dd --host https://ropsten.infura.io/93f6d417e6f541258a73bd3521a85cd5

BlockHash : 0x572c1ae6a179369d02b53994c59f4451580c8c212b7fa61b8e7f251a66dc2b6b

TransactionHash : 0x183ab4ce7a1d62d4c43f5ce5c89bf70d72771ad6f4f7b275a1903ef6b0f877b1
 
***
**Solution No:3 - Filter Transactions**

* Run a program which listens to all transactions and if the transaction corresponds to contract deployment, get transaction receipt - extract block hash/Txn Hash and store it in a registry. 
* Whenever needed search the registry for contract address deployment information.
* I assume this is similar to BlockExplorer way of capturing contract deployment information

**Files : ContractDeploymentRecorder.py, DeploymentTxnFinderWithoutEvent.py**

**ContractDeploymentRecorder.py** - Recorder which records any contract deployment/creation transaction only

**DeploymentTxnFinderWithoutEvent.py** - Consumer which should read from registry and give out deployment info of given contract.

**Result:**

01:06 ~/Documents/BlockChain/sandbox (master)

$ python3 ContractDeploymentRecorder.py --host http://127.0.0.1:7545

New Contract : 0x9FBDa871d559710256a2502A2517b794B482Db40

BlockHash : 0xcc17a1e69ec6aa5f35c755a5c13e977465a146bba364175727954a88ef3412d9

TransactionHash : 0x9e75f6f9b6046ac094c1be59968f4e72afdd918b4a351fecef4cad91ffbf45de


