**v0.1: Minimal blockclique consensus and communication**

A few nodes are present in the network from scratch, they know their IPs, they each own a roll.
They are pseudo-randomly selected to produce blocks (with no operations).
The blockclique parameters can be e.g. T=2 threads, t0=32s, F=32 blocks, no endorsements.
When a node creates a block, it shares it with all peers, who verify the block producer and update the blockclique with the consensus rule.

- Data: blocks
- Network: known fully connected p2p layout, broadcast blocks to all peers
- Consensus: Full consensus without endorsements
- Selection: Pseudo-random
- CLI API: query blocks, blockclique, current refs, anything useful for debug


**1ère étape: selection**

Config:
- Genesis blocks
- Start time (timestamp of the s_0^0 slot)
- list of Nodes (pubkey, privkey)
- the index of the current node in the list above
- t_0
- T
- RND seed

Selection:
- create crypto/rng.rs
  - implement Prng trait that implements SeedableRng and RngCore using https://rust-random.github.io/rand/rand_xoshiro/struct.Xoshiro256PlusPlus.html
  - seed with seed from config
  - use for selection
  - create an extra function to compute the selected node ID  at any thread and slot number

Block creation:
  - monitor which slots are drawn for our node index
  - as soon as one of those arrives at the current time, emit a block whose parents are the latest blocks of each thread. Get them through a function get_best_parents()
  - apply "block reception" while skipping the pure structure/signature verification

Block reception:
  - check if we already saw it (if so, ignore it)
  - verify structure
  - verify signature
  - verify that it was the creator's turn to create a block in that slot
  - if OK:
    - process the block in consensus (+ store it)
    - propagate it
  - if not, just store the hash in a limited size blacklist

Data structures:
  - Vec<Hashmap<Hash, Block>> where each of the  T elements of the vec represents a thread


**2ème étape: consensus rule**
  - graph library (find one, add anything missing to its upstream)
  - implement the consensus rule of Blockclique (voir https://gitlab.com/blockclique/blockclique/-/blob/master/blockclique_pos/block_graph.py)


**3ème étape: CLI API: système de query en direct du node**

Should include everything so that we can make a block explorer. Ideally, we should be able to reuse the block explorer from the demo (https://pos.blockclique.io/#explorer) at first.
see: https://github.com/sebastien-forestier/blockclique_webapp/blob/master/script/posapi.py

Should include:
- get_last_block : return last block (hash, creation node, thread, parents)
- get_block : get block from hash (hash, creation node, thread, parents)
- get_node : get node from publickey (blocks created)

When transactions are implemented:
- get_balance : return balance of an account from publickey
- get_transation : return the transaction from it's hash (amount, tx fee, from_address, to_address, timestamp, signature, thread, status)

**v0.2: Nodes join through full download and verify**

Uses a minimal version at first where we fully trust some peers.
Download the blocks from the set of trusted peers. Connect to nodes and listen broadcasted blocks.

**v0.3: Ledger, transaction emission, pool and verification**

Storage, ...

**v0.4: PoS Selection: rolls, snapshots, random seeding**

**v0.5: Remote API**

**v0.6: Basic Web explorer like pos.blockclique.io**


**v1.0: Testnet: Q1 2021**


**v1.1: Bootstrap join, realistic network layout, discovery, relay**


**v1.2: Transactions can have multiple output addresses, transaction timeout**


**v1.3: Endorsements**


**v1.4: smart contracts**


**v2.0: Mainnet: Q2 2022**

