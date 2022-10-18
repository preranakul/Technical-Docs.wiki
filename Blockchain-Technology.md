### History

The first decentralized blockchain was conceptualized in 2008, by Satoshi Nakamoto, a person or a group of people, whose identity is not yet public. They implemented blockchain with Bitcoin as its native cryptocurrency, the first transactable Cryptocurrency. The first successful Bitcoin transaction took almost two years, where 10,000 BTCs were paid for two pizzas. In 2010 the cost of Bitcoin was about $0.01. Gradually, Bitcoin started gaining momentum, and other Cryptocurrencies, called Altcoins, started emerging. Most of these Altcoins used Bitcoin's source code as their base code. Therefore in our next few sections, whatever we learn about Blockchain, we are referring to the 'Bitcoin' blockchain. 

## What Is Blockchain?

Satoshi Nakamoto named it a “Peer-to-Peer Electronic Cash System”.

An Internet search will pop up, “A Blockchain is a distributed, decentralized, public, digital ledger that exists across the network.” I used a similar definition in my article “[Will Blockchain be mainstreamed?](https://medium.com/blockchain-biz/blockchain-fad-or-future-3aa41fb8b216)” and received multiple questions like “how is it decentralized? “, “can you explain Blockchain in detail? “, “what is so special about it?” and so on. In this post, I will try to answer a few questions.

Knowledge of its essential elements and features is necessary to understand blockchain technology.


## 3b. Features
The basic features of Blockchain are as follows:
* Public Ledger
* Hashing algorithms
* Key Pairs
* Asymmetric Cryptography
* Merkel Tree
* Nonce
* Immutability
* Add only Blocks

### Blockchain

As the name suggests, it is a chain of Blocks. The Blocks contain transactions done using the native currency of that blockchain. Generally, these transactions happen between two entities. The blocks are timestamped and append-only. They cannot be deleted or inserted, or modified.

The blocks are chained through hashes. A newly created block points to the Hash of the previous Block, which in turn points to the previous block that points to the previous block, and so on. The first block of the blockchain is named the ‘Genesis block’. It doesn’t have a prev Hash.

Each block represents a unique value, ‘Hash’. Unique value as an email address or thumbprint. The Hash value changes even if the block’s tiniest data is altered. This append-only feature and ‘Hash’ make the blockchain immutable.

![This is a block diagram of blockchain](https://github.com/preranakul/Technical-Docs/blob/main/Slide1.jpg)

### Nodes 

The nodes are powerful computing machines in the network. The nodes communicate with each other only through messages, but they work independently; one node cannot control or influence the decisions of any other node. It is a Peer-To-Peer network. A participating node can add blocks to the Blockchain.

As this is a decentralized or peer-to-peer network, there is no centralized authority to add or validate the transactions. Here the [consensus algorithms](https://medium.com/blockchain-biz/blockchain-byzantine-fault-tolerant-55ca300fb1cd) play a vital role. Proof-Of-Work(POW) and Proof-Of-Stake(POS) are the most commonly used consensus algorithm. Bitcoin, the largest Cryptocurrency, uses POW, whereas the second largest Crypto, Ethereum, recently moved from POW to POS.

As bitcoin uses POW, we will see how the node gets chosen to add the block in the POW blockchain. The nodes will have to solve a complex puzzle. A node that solves it first can add a block to the blockchain. Once a block is added to the blockchain, other nodes also update their copy with the new block. This is how it is a decentralized and distributed system, which eliminates the need for the central authority and makes the system more transparent, and reduces the costs associated with the centralized authority.

### Mining 

When a node adds a block to the blockchain, it gets awarded tokens or native currency coins, which are newly generated currency or mined coins. This is called mining. In real life, when one digs down a gold mine, mines or generates the gold. Similarly, when a miner node generates a block and adds it to the blockchain, they mine new coins.

Over the years, the difficulty of the puzzles increased so high that miners or nodes started pooling their computing powers to generate the blocks to form mining pools.

Thus ‘Mining’ is an incentivized feature of blockchain, which ensures smooth peer-to-peer operation of the blockchain though it is not mandatory.

### Public Ledger 

The blockchain is a public ledger, meaning the transactions are publicly available for viewing, making it transparent. If you go to [blockchain.com](https://www.blockchain.com/explorer/assets/BTC) you can see the transactions. This is like putting all bank transactions on the Billboard for public viewing. The only difference is that the transactions contain bitcoin addresses, not the owner details. Though the owner names are not associated with the bitcoin addresses, one can track the activities and actions and track down the owner related to a particular bitcoin address. Thus it is not anonymous but a pseudonymous system. This is why financial institutions consider the blockchain less secure and lack privacy.

This public ledger is protected and secured on various levels with the implementation of the following features:

Bitcoin Address which helps achieve pseudonymity, Asymmetric (Cryptographic) key pairs — Private and Public Key pairs- ensure there is no double spending and secured transactions, Merkel tree, and Hashing Algorithms make the system immutable and hard to solve but easy to verify, helping achieve immutability in the blockchain.

Thus Blockchain is an immutable, distributed, decentralized, public digital ledger. It is a complex digital Peer-to-Peer payment system that ensures transparency and integrity of the transactions avoiding unnecessary frills and costs of traditional centralized systems.
