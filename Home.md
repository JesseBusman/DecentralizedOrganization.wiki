Please don't use this smart contract in production yet. It is under construction, and has not been properly audited yet.

This decentralized organization smart contract supports the following features:
- Shares are always freely transferable.
- Shares function like ERC20 tokens.
- Anyone can submit a proposal.
- Anyone with at least 1 share can vote on a proposal.
- 1 share counts as 1 vote.
- Any amount of proposal votes can be ongoing simultaneously.
- A proposal consists of a list of transactions to execute. A transaction can perform one of the following actions:
   * Sending Ether
   * Sending tokens
   * Distributing Ether (or tokens) among shareholders
   * Calling a function on another smart contract
   * Changing the organization settings
   * Deploying a new smart contract
   * Minting new shares
   * Destroying shares (can only be done if those shares are owned by the organization itself)
   * Place buy and/or sell orders on decentralized exchanges
- Different voting requirements can be specified for different transaction types. A transaction type is defined by the destination address, the Ether value and the data. Parts of the transaction type can be wildcarded.
- Voting requirements consist of:
   * The percentage of shares that need to have voted. This consists of 4 parameters, for example: 50% during the first 3 days, linearly reducing to 10% during the following 2 weeks.
   * The percentage of YES+NO votes that needs to be YES. For example: 51%
- There are 6 types of votes that can be submitted:
   * Permanent YES
   * YES
   * Permanent NO
   * NO
   * Actively abstain (your shares will count as having voted towards the quorum, but they will not count towards the percentage of YES and NO votes)
   * Passively abstain (your shares will not count as having voted towards the quorum. Passively abstaining is basically declaring your intention not to vote.)
- If the organization owns some of its own shares, those shares will count as non-existent from the perspective of the vote counting rules.
- The organization can refund the transaction fees used to execute an accepted proposal. (a maximum refunded gas price can be configured)
- Subcontracts can be added to in effect add specialized code to the organization contract. This can be used to implement roles and budgeting.



Yes, the shareholder system and the voting process could be implemented as subcontracts. That would create a nice generalization. However, for the Decentralized Organization use case I have decided not to do this because you would need to deploy multiple contracts. Also, the source code would have to be split into separate contracts. Also, transaction fees would be slightly higher because of the additional CALL's between the various contracts. In the future I will probably maintain a second repository with this generalization.