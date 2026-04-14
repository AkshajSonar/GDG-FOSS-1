# Tech Deep Dive: Web3
**Written by:** Dhruvika Rawat / LCB2025012

---

## The Hook: Why I Chose This Stack
I chose this stack because right now I think I have explored web3 the most. 

## Under the Hood: How it Works
Web3: First you need to get familiar with blockchain technology.
-> Blockchain is a decentralized ledger where data is stored in blocks and linked using cryptographic hashes.

-> A key component in web3 is wallets it's the user's identity on blockchain. Wallets like metamask allows you to
store private keys and authorize transactions.

-> Then comes smart contracts, you write smart contracts in solidity. Solidity is a programming language for Ethereum
and it looks like JS + C++. Ethereum is a global decentralized computer where anyone can deploy programs. Smart contracts
are self-executing programs deployed on blockchain network such as ethereum or testnets like sepolia. They define the logic of decentralized apps.

-> Openzeppelin is a library of pre written smart contract templates. Like if you want to create an NFT, instead of writing the whole
contract from scratch you just import openzeppelin's ERC-721 contract.

-> The most important part is frontend integration. Libraries like ether.js and web3.js are used to connect frontend applications
with the blockchain and interact with smart contracts.

-> Tools like foundry are used to compile, test and deploy smart contracts directly from the local environment rather than
browser based environment like Remix IDE.


## The Trade-offs: Pros and Cons
Pros : Decentralization, transparency, security, user ownership
Cons: high gas fees, steep learning curve, smart contract risks, a niche domain

## From Theory to Practice: Overcoming Roadblocks
For theory it was confusing understanding so many concepts and terms like hashing, ledgers, testnets, wallets, contracts, gas fees and more.
Learning solidity was hard because it was different from traditional programming. I felt that web3 learning graph was steep and 
complex for a beginner to grasp all the concepts. For practice, we were given a marketplace assignment where I wrote three seperate contracts
for tokens, NFTs and marketplace functionality. The challenges I faced were contract interactions, debugging errors and deployment issues
such as transaction failures. I tried analyzing error messages and simultaneously testing on testnets which improved my web3 development workflow.
