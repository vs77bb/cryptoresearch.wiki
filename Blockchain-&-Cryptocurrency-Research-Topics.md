# Cryptoeconomics & More: Blockchain Research Opportunities

This document aims to compile together different efforts to work towards both applied and fundamental blockchain and cryptoeconomic research. The goal is to give a broad picture of the outstanding topics of research and current community efforts. The intention for this document is to be a central repository for those interested. Whether simple intellectual curiousity, or looking to get involved in research, here are areas where immediate contributions can be made to the ecosystem. 

For those who wish to take on a particular topic, sample outputs include peer-reviewed academic papers, technical reports, cryptoeconomic models. For those who would like to contribute to this document with additional research currently not listed, please submit a pull request. 

This list draws heavily from multiple sources, including the Ethereum Foundation, IC3, and []. 

_A note to early contributers:_ Before distributing this compiled list, we plan to to reach out to the parties cited to ensure they understand our goal is simply to compile (and make easier) the process for people to see the different work being done in the cryptocurrency space, and to increase visibility for potential research collaborations. 

* [**SoK: Research Perspectives and Challenges for Bitcoin and Cryptocurrencies**](http://www.jbonneau.com/doc/BMCNKF15-IEEESP-bitcoin.pdf)
* [**Decentralized Systems Lab: University of Illinois, Dept of Electrical & Computer Engineering**](http://decentralize.ece.illinois.edu/)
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
What centralized protocols can be decentralized (while preserving guarantees)?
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

## Topic 1: Scalability & Performance of Blockchains
Scaling up blockchains to handle intensive global workloads for both permissionless decentralized blockchains, and permissioned/consortium blockchains supporting > 100,000 transactions/sec.

### Ongoing Projects
* Plasma
* TrueBit 
* [Generalized State Channels; Liam Horne, Jeff Coleman](https://medium.com/l4-media/generalized-state-channels-on-ethereum-de0357f5fb44)
* [Sprites & State Channels; Andrew Miller](https://arxiv.org/abs/1702.05812)
* Sharding 
* [Ethereum Scalability R&D Subsidy Programs](https://blog.ethereum.org/2018/01/02/ethereum-scalability-research-development-subsidy-programs/)

## Topic 2: Correctness By Design & Construction 
Making it easy, and even automatic, for blockchain developers to produce secure protocols and code, by utilizing (1) programming language techniques to create correct code, and (2) cryptographic protocols with security proofs.

## Topic 3: Confidentiality 
Combining transparency with confidentiality in blockchains, by utilizing (1) cryptographic techniques, as well as (2) trusted-hardware.

## Topic 4: Authenticated Data Feeds 
Supporting a robust ecosystem of trustworthy data feeds for blockchains and contributing high-trust data feed solutions.

## Topic 5: Safety & Compliance 
Enabling techniques and protocols for effective monitoring and targeted intervention in blockchains, informed by evaluations of traditional contract law and risks of crime in smart contracts.

## Topic 6: Interoperability of Blockchains
Blockchain interoperability aims to make easier the process of independently designed blockchains to integrate well with each other, in a common protocol. 

* Hash timelock atomic swaps
* Relays 

### Ongoing Projects
* Tendermint
* 0x Protocol

## Topic 7: Tragedy of the Commons
Forked directly from [Ethereum Foundation - Problems (old)](https://github.com/ethereum/wiki/wiki/Problems#11-decentralized-public-goods-incentivization).

Problem: Come up with and implement methods for incentivizing public goods production in a decentralized environment.

> The tragedy of the commons develops in this way. Picture a pasture open to all. It is to be expected that each herdsman will try to keep as many cattle as possible on the commons. Such an arrangement may work reasonably satisfactorily for centuries because tribal wars, poaching, and disease keep the numbers of both man and beast well below the carrying capacity of the land. Finally, however, comes the day of reckoning, that is, the day when the long-desired goal of social stability becomes a reality. At this point, the inherent logic of the commons remorselessly generates tragedy.

> As a rational being, each herdsman seeks to maximize his gain. Explicitly or implicitly, more or less consciously, he asks, "What is the utility to me of adding one more animal to my herd?" This utility has one negative and one positive component.

> 1) The positive component is a function of the increment of one animal. Since the herdsman receives all the proceeds from the sale of the additional animal, the positive utility is nearly +1.

> 2) The negative component is a function of the additional overgrazing created by one more animal. Since, however, the effects of overgrazing are shared by all the herdsmen, the negative utility for any particular decision-making herdsman is only a fraction of –1.

> Adding together the component partial utilities, the rational herdsman concludes that the only sensible course for him to pursue is to add another animal to his herd. And another; and another... But this is the conclusion reached by each and every rational herdsman sharing a commons. Therein is the tragedy. Each man is locked into a system that compels him to increase his herd without limit--in a world that is limited. Ruin is the destination toward which all men rush, each pursuing his own best interest in a society that believes in the freedom of the commons. Freedom in a commons brings ruin to all.

### Existing Literature
* [Tragedy of the Commons. Hardin, Garrett. Science, 1968](http://science.sciencemag.org/content/162/3859/1243.full) 
* [Rules, Games, & Common Pool Resources. (Ostrom)](https://books.google.com/books?hl=en&lr=&id=DgmLa8gPo4gC&oi=fnd&pg=PR13&dq=Common+Pool+Resource+ostrom&ots=N5TCtkwgRJ&sig=3BbBRaMwhly7Ho-C7eBnWciyXx4#v=onepage&q=Common%20Pool%20Resource%20ostrom&f=false) 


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