**Methods:**
[called when Data notifies of the arrival of a new block, return value used to update the status of the block stored in Data]
- **checkBlock(block)** and **checkTransaction(transaction)** => check bx/tx validity and return:
	- UNVERIFIED if something was not verified (e.g. a parent is missing)
	- VALID if the object is valid from the consensus perspective
	- INVALID if the object is invalid from the consensus perspective


[called when Data notifies of the arrival of a new block, after checking its validity with checkBlock]
- **addBlock(block)** => add a VALID block to the consensus structure

[called when API wants some data]
- **getBlockclique()**
- **getCurrentReferences()**


**Emitted messages:**
BlockFinalityChange => finality status change for a block. Data will be called to update block finality status

TODO: qui détecte qu’une tx non incluse devient invalide (ex: parce que son anchor devient stale ou trop ancien) ?

**Local data:**
See https://gitlab.com/blockclique/blockclique/-/blob/master/blockclique_pos/block_graph.py
- T, t0, F
- queue of blocks to process
- graph of recent blocks
- incremental_graph: head (unsettled blocks) of G
- tsort_incr_graph
- direct_incompatibility_graph
- constraint_graph
- compatibility_graph
- current_references
- blockclique
- cliques
- last_removed_final