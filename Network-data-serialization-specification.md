Serialization - Desérialization format:

Common struct
 - Vec are encoded with the size of the vec and vec data: {VarInt(u32) Vec size} {Hash}...{Hash}
 - Option are not encoded: to be defined because only a Vec<option> to encode.
 - String: use into_bytes(self) -> Vec<u8, Global> and format: {VarInt(u32) Vec size} {elm1}..{elm N}
 - IpAddr: {0}{Ipv4Addr} or {1} Ipv6Addr
 - Ipv4Addr: use fn octets(&self) -> [u8; 4]
 - Ipv6Addr: use fn octets(&self) -> [u8; 16]
 - Integer using VarInt.

Massa struct:

| Name  | Data  | Format  |
|---|---|---|
|  Hash | Size: Fixe = HASH_SIZE_BYTES<br>struct Hash(bitcoin_hashes::sha256::Hash)<br>Function to_bytes(&self) | [u8; HASH_SIZE_BYTES]  |
|  PublicKey| Size: PUBLIC_KEY_SIZE_BYTES<br>PublicKey(secp256k1::PublicKey)<br>Function to_bytes(&self) | [u8; PUBLIC_KEY_SIZE_BYTES]  |
| Signature| Size:SIGNATURE_SIZE_BYTES<br>Signature(secp256k1::Signature)<br> Function to_bytes(&self) | [u8; SIGNATURE_SIZE_BYTES]   |
| Operations | Size: fixed=u8 enum type + size of each enum<br>enum Operation {<br>Transaction(TransactionContent, Signature),<br>} |  For Operation::Transaction => {1u8}{TransactionContent}{Signature} |
| TransactionContent | Size: fixed=u64+PUBLIC_KEY_SIZE_BYTES+HASH_SIZE_BYTES+u64+u64<br>struct TransactionContent {<br>expire_slot: u64<br>sender_pubkey: PublicKey,<br>receiver_addr: Hash,<br>  amount: u64,<br>fee: u64,<br>}  |  {VarInt(u64) expire_slot}{VarInt(u64) amount}{VarInt(u64) fee}{PublicKey}{Hash} |
| Slot| Size: Fixed = u64+u8<br>struct Slot {<br>pub period: u64,<br>pub thread: u8,<br>}  | {VarInt(u64)period}{u8}  |
|  BlockHeader | Size: variable due to parents and endorsements vector. Parents size is specific to the blockchain and can be fixed with config.<br>struct BlockHeader {<br> pub creator: PublicKey,<br> pub slot: Slot,<br> pub roll_number: u32,<br> pub parents: Vec<Hash>,<br> pub endorsements: Vec<Option<Signature>>,<br> pub out_ledger_hash: Hash,<br> pub operation_merkle_root: Hash,<br>} | {VarInt(u32) roll_number} {VarInt(u32) Vec size} {Hash}...{Hash} {VarInt(u32) Vec size} {Option??}..{Option??} {Hash parents (config size)} {Hash out_ledger_hash} {Hash operation_merkle_root} {PublicKey} {Slot}  Remove the None from endorsement Vec<Option>?  |
| Block | Size: Variable: BlockHeader + operations<br>Block {<br>pub header: BlockHeader,<br>pub operations: Vec<Operation>,<br>pub signature: Signature,<br>}  | {BlockHeader} {VarInt(u32) Vec size} {Operation}..{Operation} {Signature}  |
| EndorsementContent|  Size: Fixed: u32+u64+Hash+u32<br>struct EndorsementContent {<br>pub thread_number: u32,<br>pub slot_number: u64,<br>pub block_hash: Hash,<br>pub endorser_roll_number: u32,<br>} | {VarInt(u32) thread_number} {VarInt(u64) slot_number} {VarInt(u64) endorser_roll_number} {Hash}  |
| NodeId | Size: Fixed=PUBLIC_KEY_SIZE_BYTES<br>struct NodeId(pub PublicKey)<br> use to_bytes(&self) from PublicKey | [u8; PUBLIC_KEY_SIZE_BYTES] |
|  |  |  |
