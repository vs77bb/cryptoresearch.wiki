# Cryptoeconomics & More: Blockchain Research Opportunities

This document aims to compile together different efforts to work towards both applied and fundamental blockchain and cryptoeconomic research. The goal is to give a broad picture of the outstanding topics of research and current community efforts. The intention for this document is to be a central repository for those interested. Whether simple intellectual curiousity, or looking to get involved in research, here are areas where immediate contributions can be made to the ecosystem. 

For those who wish to take on a particular topic, sample outputs include peer-reviewed academic papers, technical reports, cryptoeconomic models. For those who would like to contribute to this document with additional research currently not listed, please submit a pull request. 

This list draws heavily from multiple sources, including the Ethereum Foundation, IC3, and []. 

_A note to early contributers:_ Before distributing this compiled list, we plan to to reach out to the parties cited to ensure they understand our goal is simply to compile (and make easier) the process for people to see the different work being done in the cryptocurrency space, and to increase visibility for potential research collaborations. 

* [**SoK: Research Perspectives and Challenges for Bitcoin and Cryptocurrencies**](http://www.jbonneau.com/doc/BMCNKF15-IEEESP-bitcoin.pdf)
* [**Decentralized Systems Lab: University of Illinois, Department of Electrical & Computer Engineering**](http://decentralize.ece.illinois.edu/)
* **Ethereum Foundation: Research Problems** [**(Vlad Zamfir)**](https://github.com/ethereum/research/wiki/Problems) |
[**(David Ernst)**](https://github.com/ethereum/wiki/wiki/Problems#11-decentralized-public-goods-incentivization)
* [**The Initiative For Cryptocurrencies & Smart Contracts: Cornell University**](http://www.initc3.org/projects.html)

# Fundamental Research Topics

## Topic 1. Economics in Distributed Systems 
Define, outline, and test algorithmic incentive mechanisms which provide cryptoeconomic security.   

### Existing Literature
* [**"Distributed Systems Meets Economics";** Wang, Microsoft Research Asia](https://www.usenix.org/legacy/event/hotcloud10/tech/full_papers/WangH.pdf)
* [**"Understanding Incentives: Mechanism Design Becomes Algorithm Design";** Cai, MIT](https://arxiv.org/pdf/1305.4002.pdf)
 
## Topic 2. Exploring The Limits Of Decentralization
What centralized protocols can be decentralized (while preserving guarantees) 
* At what cost in protocol overhead?
* Are there limits to scalability?
* Only because of the requirement for shared state?
* At what cost in incentivization? What are the limits to incentivization?
* Limits to attribution
* Limits to mechanism budgets
* With how much security (against coordinated choice, trusted majority required)?
* Limits to fault tolerance
* e.g. in objective protocols and subjective protocols

### Existing Literature
* 

# Applied Research Topics
## Topic 1: Tragedy of the Commons
Forked directly from [Ethereum Foundation - Problems (old)](https://github.com/ethereum/wiki/wiki/Problems#11-decentralized-public-goods-incentivization).

Problem: Come up with and implement methods for incentivizing public goods production in a decentralized environment.

One of the challenges in economic systems in general is the problem of "public goods". For example, suppose that there is a scientific research project which will cost $1 million to complete, and it is known that if it is completed the resulting research will save one million people $5 each. In total, the social benefit is clear: if everyone contributes $1, then each individual person will see a benefit of $5 - $1 = $4 for $4 million total. However, the problem is that from the point of view of each individual person contributing does not make sense - whether or not you contribute has close to zero bearing on whether enough money will be collected, so everyone has the incentive to sit out and let everyone else throw their money in, with the result that no one does.


## Topic 2: Scaling and Performance of Blockchains
Scaling up blockchains to handle intensive global workloads for both permissionless decentralized blockchains, and permissioned/consortium blockchains supporting > 100,000 transactions/sec.

### Ongoing Projects
* Plasma
* TrueBit 
* [Generalized State Channels; Liam Horne, Jeff Coleman](https://medium.com/l4-media/generalized-state-channels-on-ethereum-de0357f5fb44)
* [Sprites & State Channels; Andrew Miller](https://arxiv.org/abs/1702.05812)
* Sharding 
* [Ethereum Scalability R&D Subsidy Programs](https://blog.ethereum.org/2018/01/02/ethereum-scalability-research-development-subsidy-programs/)

## Topic 3: Correctness By Design & Construction 
Making it easy, and even automatic, for blockchain developers to produce secure protocols and code, by utilizing (1) programming language techniques to create correct code, and (2) cryptographic protocols with security proofs.

## Topic 4: Confidentiality 
Combining transparency with confidentiality in blockchains, by utilizing (1) cryptographic techniques, as well as (2) trusted-hardware.

## Topic 5: Authenticated Data Feeds 
Supporting a robust ecosystem of trustworthy data feeds for blockchains and contributing high-trust data feed solutions.

## Topic 6: Safety & Compliance 
Enabling techniques and protocols for effective monitoring and targeted intervention in blockchains, informed by evaluations of traditional contract law and risks of crime in smart contracts.

## Topic 7: Interoperability of Blockchains
Blockchain interoperability aims to make easier the process of independently designed blockchains to integrate well with each other, in a common protocol. 

* Hash timelock atomic swaps
* Relays 

### Ongoing Projects
* Tendermint
* 0x Protocol

# Tactical Research Topics
## Modeling Participant Behavior In Cryptoeconomic Protocols
### Potential Subtopics
* 1. Simple (crash) faults
* 2. Byzantine faults (arbitrary)
* 3. [Byzantine-Altruistic-Rational (BAR) model](http://www.cs.utexas.edu/users/dahlin/projects/bft/#BAR)
* 4. Uncoordinated majority (e.g., as in selfish mining)
* 5. Coordinated choice
* 6. Bribing attacker (as in P+epsilon attacks or iceman)
* 7. Behavioral economics models (endowment effect, loss aversion, morality, etc.)
* 8. Blackmail
* 9. Quantifying cooperative interactions among agents

# Potential Research Topics (TBD)
## Coordination Costs
Economists typically talk about “transaction costs” but I’m deliberately using the term “coordination costs”. Transactions (a la Coase) typically involve money, and certainly require at least contractual obligations. Coordination by contrast only depends on voluntary cooperation. Transaction costs will always be higher than coordination costs, because transactions require the ability to enforce the terms of the transaction. This imposes additional costs — often enormously larger costs.