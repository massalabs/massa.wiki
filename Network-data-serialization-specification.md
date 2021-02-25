Serialization - Desérialization format:

Common struct

Vec\<T\>:

| Field  | Encoding  |
|---|---|
| len | {VarInt(usize)} |
| T x Vec.len()| T encoding |

IpAddr:
| Field  | Encoding  |
|---|---|
| type | {0} for V4, {1} for V6 |
| value | [u8; 4] for v4 , [u8; 16] for v6 |

String:
| Field  | Encoding  |
|---|---|
| len | {VarInt(usize)} |
| content | [u8, LEN] |

Integers:
| Field  | Encoding  |
|---|---|
| value | {VarInt(int)} |

Massa struct:

Hash:
| Field  | Encoding  |
|---|---|
| value | [u8; HASH_SIZE_BYTES] |

PublicKey:
| Field  | Encoding  |
|---|---|
| value | [u8; PUBLIC_KEY_SIZE_BYTES] |

Signature:
| Field  | Encoding  |
|---|---|
| value | [u8; SIGNATURE_SIZE_BYTES] |

Operations::Transaction:
| Field  | Encoding  |
|---|---|
| Transaction| {1u8} |
| TransactionContent| {TransactionContent} |
| Signature| {Signature} |

TransactionContent:
| Field  | Encoding  |
|---|---|
| expire_slot| {VarInt(u64)} |
| sender_pubkey| {PublicKey} |
| receiver_addr| {Hash} |
| amount| {VarInt(u64)} |
| fee| {VarInt(Signature)}

Slot:
| Field  | Encoding  |
|---|---|
| period | {VarInt(u64)} |
| thread | {u8} |

BlockHeader:
| Field  | Encoding  |
|---|---|
| creator| {PublicKey} |
| slot| {Slot} |
| roll_number| {VarInt(u32)} |
| parents| {Hash} * nb parents in configuration |
| endorsements len()| {VarInt(usize)} |
| Option\<Signature\> | None: {0}<br>Some(signature>{{1}{Signature}|
| out_ledger_hash|{Hash} |
| operation_merkle_root |{Hash}|

Block:
| Field  | Encoding  |
|---|---|
| header| {BlockHeader} |
| operations len()| {VarInt(usize)} |
| \<Operation\>| {Operation}|
| signature| {Signature}|

EndorsementContent:
| Field  | Encoding  |
|---|---|
| thread_number| {VarInt(u32)} |
| slot_number| {VarInt(u64)} |
| block_hash| {Hash}|
| endorser_roll_number| {VarInt(u32)}|

NodeId:
| Field  | Encoding  |
|---|---|
| value | [u8; PUBLIC_KEY_SIZE_BYTES] |

