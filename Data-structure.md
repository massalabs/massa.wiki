Block:
- Hash of parents
- Hash of the ledger
- Endorsements
- Transactions
- Signature

Endorsement (inside block):
- signature

Endorsement (emitted):
- thread id
- slot id
- roll id
- signature

Operation::Transaction:
- slot
- public key of emitter
- public key of receiver
- slot id of end of validity
- amount
- transaction fees
- signature

## TODOs
- How to handle transactions that have a end of validity date that is extremely far ?

## FAQ:
**Transactions have a fixed size ?**

For now yes, but it will change if we include transactions from multiple addresses to multiple addresses.

**Why include a validity period for transactions ? What happens if the transaction is not included in a block before the blockchain reaches the end of validity slot ?**

Transactions have a validity period so that they cannot be used later by some malicious user. In a high throughput architecture, we cannot check if a transaction has been already included in the blockchain in the far past. This validity period allow us to keep only recent transactions. This also put an upper bounds on the time that a transaction takes to be included in the blockchain. It might be useful for some applications where you want to know with certainty if the transactions is included or not (e.g. paiements).

**Is a transaction at risk of being not included if the transactions fees are lower than other transactions ?**

If the network is not saturated then a transaction should always end up included has it is always profitable to include the transaction from a block creator perspective. If the network is saturated then most likely, only transactions with highest fees will be included. But this should not happen in our high throughput architecture.