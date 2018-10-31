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
   * Distributing Ether among shareholders
   * Calling a function on another smart contract
   * Changing the organization settings
   * Deploying a new smart contract
   * Minting new shares
   * Destroying shares (can only be done if those shares are owned by the organization itself)
   * Place buy and/or sell orders on decentralized exchanges
- Different voting requirements can be specified for different transaction types. A transaction type is defined by the destination address, the Ether value and the data. Parts can be wildcarded.
- Voting requirements consist of:
   * The percentage of shares that need to have voted. This consists of 3 parameters, for example: 50% at the time the proposal was submitted, 10% after 2 weeks. (linear reduction during this time period)
   * The percentage of YES+NO votes that needs to be YES. For example: 51%

- The organization can refund the transaction fees used to execute an accepted proposal. (a maximum refunded gas price can be configured)
- Subcontracts can be added to in effect add specialized code to the organization contract. This can be used to implement roles and budgeting.
