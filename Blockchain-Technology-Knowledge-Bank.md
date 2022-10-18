

## Table Of Contents
1. [Is this for you?](https://github.com/preranakul/Technical-Docs/wiki/Is-this-for-you%3F)

2. [Introduction](#Introduction)

3. [What Is Blockchain?](#What-Is-Blockchain)  
   3a. History    
   3b. Features 
4. [Bitcoin](#Bitcoin)
5. [Blockchain2](https://github.com/preranakul/Technical-Docs/wiki/Blockchain-Technology)
  

## Is this for you?

Yes, if the answer to any of the following questions is yes, then this is for you.

  * Have you ever invested in Cryptocurrencies like bitcoin, Ethereum, Shiba Inu, Dogecoin, Litecoin, or any other Digital coins, but still, do phrases 
    ‘Smart Contract’, ‘DeFi’, and ‘DAO’ seem like alien language?
  * Are you inquisitive about the terms ’bitcoin’, ‘ether’, ‘dogecoin’ ‘Shiba Inu’, and ‘NFT’ and their super fluctuating prices?
  * Are you a Middle schooler or a Highschooler or a Freshman following NFTs or fascinated by   ‘Metaverse’ or into online gaming?
  * Do you believe the  ‘bitcoin’, ‘blockchain’, ‘NFT’, ‘Metaverse’ etc are all fancy fads for the next generation or only tech-savvy people?
  * You have never heard the term ‘blockchain’, ‘bitcoin’, or any of that sort but always like to explore, and learn new things or technologies.

You may want to read this book as you will learn something new, find some interesting information, and something to think about.

## Introduction

In 2017, for the first time, I heard the term ‘Bitcoin’. Out of curiosity, we invested a tiny amount in an (online) mining pool. “Whoa” it turned out profiteering. After some time, we bought a couple of Ethereum coins, 'Ethers’. At that time I did not know anything except the terms. Gradually I started tracking the prices and got fascinated by the numbers, graphs, price fluctuations, in general, the whole Crypto thing.
What is bitcoin? What is mining? How can you mine a Currency, after all, it’s not gold which can be mined, flooded with so many questions, Obviously I started googling, gaining some information and brief knowledge about it 
Eventually learned about the ‘Smart Contract’, an agreement, which is a small piece of code, that executes automatically when the required conditions are met without needing any intervention from (authoritative) the third party, ie. an auto executable agreement between two entities, ensuring transparency and integrity. These two virtues inspired me to dig in further, not just learn more about it but get my hands dirty, and master the art. 
The learning was not easy or quick though there were multiple sources available. This being an open source technology, at least at that time there was not a particular standard course or certification which would cover all of its aspects. Under its Umbrella, there are hundreds of currencies, applications, and use-cases, also it is continuously evolving. Cryptocurrencies, DeFi, ICOs, Tokenization, Smart Contracts, DAOs, NFTs, and Metaverse every entity requires its own deep study to be done. After spending several hours for several days I could get a little grasp of it. 

During this journey of learning, whenever I got an opportunity, I always tried to discuss it with friends or acquaintances, who I knew were crypto investors. But shortly I realized that many of them were just riding the wave (like I used to be once) but had very little or no knowledge about the fundamental technology or anything beyond the transactional knowledge of that particular Cryptocurrency.
My teenage sons are NFT followers, interested in online gaming and Metaverse. In nearby future, I am sure they will want to explore the NFT market and create and trade the NFTs themselves. I would want them to take informed decisions and not just flow with the trend, they should at least be aware of the ABC of the technology.

Though advancing exponentially, it's yet to reach its true potential, though the number of businesses accepting Cryptos is increasing it has yet to be accepted in mainstream worldwide. It will grow and flourish if more people, developers, businesses, and communities know about it, and work towards strengthening it. This thought inspired me to give my little contribution. I am creating this material with beginners, Crypto enthusiasts in mind and have tried to keep it simple and easy to understand. 

I am hopeful if you are reading this you will find it useful and comprehensive. Thank you


### 3a. History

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



  

