# Blockchain Technology

## Table Of Contents
1. [Is this for you?](#Is-this-for-you?)

2. [Introduction](#Introduction)

3. [What Is Blockchain?](#What-Is-Blockchain)  
   3a. History 
   3b. Features 
4. [Bitcoin](#Bitcoin)
  

## Is this for you?

Yes, if the answer to any of the following questions is yes, then this is for you.

  * Have you ever invested in Cryptocurrencies like bitcoin, Ethereum, Shiba Inu, Dogecoin, Litecoin  or any other Digital coins but still ‘Smart 
    Contract’, ‘DeFi’, ‘DAO’ seem like an alien language?
  * Are you inquisitive about the terms ’bitcoin’, ‘ether’, ‘dogecoin’ ‘Shiba Inu’, ‘NFT’ and their super fluctuating prices?
  * Are you a Middle schooler or a Highschooler or a Freshman following NFTs or fascinated by   ‘Metaverse’ or into online gaming?
  * Do you believe the  ‘bitcoin’, ‘blockchain’, ‘NFT’, ‘Metaverse’ etc are all fancy fads for the next generation or only tech-savvy people?
  * You have never heard the term ‘blockchain’, ‘bitcoin’ or any of that sort but always like to explore, and learn new things or technologies.

You may want to read this book as you will learn something new, find some interesting information and something to think about.

## Introduction

In 2017, for the first time, I heard the term ‘Bitcoin’. Out of curiosity, we invested a tiny amount in a (online) mining pool. “Whoa” it turned out profiteering. After some time, we bought a couple of Ethereum coins, 'Ethers’. At that time I did not know anything except the terms. Gradually I started tracking the prices and got fascinated by the numbers, graphs, price fluctuations, in general, the whole Crypto thing.
What is bitcoin? What is mining? How can you mine a Currency, after all, it’s not gold which can be mined, flooded with so many questions, Obviously I started googling, gaining some information and brief knowledge about it 
Eventually learned about the ‘Smart Contract’, an agreement, which is a small piece of code, that executes automatically when the required conditions are met without needing any intervention from (authoritative) the third party, ie. an auto executable agreement between two entities, ensuring transparency and integrity. These two virtues inspired me to dig in further, not just learn more about it but get my hands dirty, and master the art. 
The learning was not easy or quick though there were multiple sources available. This being an open source technology, at least at that time there was not a particular standard course or certification which would cover all of its aspects. Under its Umbrella there are hundreds of currencies, applications and use-cases, also it is continuously evolving. Cryptocurrencies, DeFi, ICOs, Tokenization, Smart Contracts, DAOs, NFTs, and Metaverse every entity requires its own deep study to be done. After spending several hours for several days I could get a little grasp of it. 

During this journey of learning, whenever I got an opportunity, I always tried to discuss it with friends or acquaintances, who I knew were crypto investors. But shortly I realized that many of them were just riding the wave (like I used to be once) but had very little or no knowledge about the fundamental technology or anything beyond the transactional knowledge of that particular Cryptocurrency.
My teenage sons are NFT followers, interested in online gaming and Metaverse. In nearby future, I am sure they will want to explore the NFT market, create and trade the NFTs themselves. I would definitely want them to take informed decisions and not just flow with the trend, they should at least be aware of the ABC of the technology.

Though advancing exponentially, it's yet to reach its true potential, though the number of businesses accepting Cryptos is increasing it has yet to be accepted in mainstream worldwide. It will grow and flourish if more people, developers, businesses and communities know about it, work towards strengthening it. This thought inspired me to give my little contribution. I am creating this material with beginners,Crypto enthusiasts in mind and have tried to keep it simple and easy to understand. 

I am hopeful if you are reading this you will find it useful and comprehensive. Thank you



## What Is Blockchain?

As a name suggests, it is a chain of Blocks. The Blocks contain transactions, that take place in the native currency of that blockchain. Generally, these transactions happen between two entities. 
Let's say on the beach you pay an ice-cream seller $5 and buy an ice-cream. Here is a transaction your amount gets reduced by $5 and the icecream seller gets richer by $5. 
How are these blocks chained? The blocks are connected through the 'Hash' of the block. We will get to know "what is Hash? How is it calculated?" in the following topics. For the time being, let us just understand that each block has a 'Hash' and is a unique value that no other block will have. You can consider unique value as your email address or thumbprints. 
A newly formed block will contain (point to) Hash of the previous block, which in turn will contain the Hash of its previous block and so on. The first block, Genesis block, in the blockchain will not have PrevHash value as there is no block before.

![This is block diagram of blockchain](https://github.com/preranakul/Technical-Docs/blob/main/Slide1.jpg)


### 3a. History
The first decentralized blockchain was conceptualized in 2008, by Satoshi Nakamoto, a person or a group of people, whose identity is not yet public. They implemented blockchain with Bitcoin as its native cryptocurrency, the first transactable Cryptocurrency, with highest market cap. 
This
  

###Features


The newly occurred transactions are combined  or clubbed togather to form a block. Once a block is formed, it needs to be added to the chain.
The nodes do the necessary calculations to prove that the block is valid.
If the block is valid then only it can added to the chain. Here the poin
Ter is prevHash, i.e., Hash of the previous block.
A node which adds the block to the chain receives newly created coins, this is called mining.
Once the block is created, it is broadcasted to other nodes in the network. 
Other node will validate the transactions once they are valid, the nodes accept the block. Which means they will add the next block with the prevhash set to the current block. 


Blockchain was first implemented by an entity named Satoshi Nakamoto in 2009. Bitcoin, a Peer to Peer digital currency, is the first transactable Cryptocurrency , is its first and the most popular use case. So we will see the bitcoin implementation and know/ learn about blockchain Technology.    
Let’s know about few important terms
Peers : Crypto accounts participating in the transactions
Native currency: every blockchain technology will have its own currency in which transactions take place, here Bitcoin is native currency
Hash : it is predefined sized value, Hash is calculated applying Hashing algorithm (like SHA 256) on a chunk of data, here the Transactions
prevHash: Hash of the previous block.
Merkel Tree: (add a diagram)
Each transaction is hashed, two neighboring transactions are rehashed , the structure forms Merkel tree
Merkel Root or Hash Root : Final hash of all the hashes of the transactions
Mining: A reward generated for the node which adds a block to the chain
POW- Proof of work
Asymmetric Cryptography: private/ public key.
