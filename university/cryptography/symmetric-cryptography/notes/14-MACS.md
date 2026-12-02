![[random_oracles_lecture_13.pdf]]

# MACs
Rememinder - prevents Eve from impersonating Alice

# MACs from Hash Functions
Often hash and macs we build don't line up in length.

# HMAC
Assuming we have a good hash function, we can build a MAC from it.

1. Could just hash the message and key and use the result as the tag
	1. Message and hash, and hash and message are both broken however.
## Prepend the Key - Length Extension Attack
Hash key message.
If hash is truly random, then this is perfectly fine. But most hash functions are based on Merkle-Damgard, which is strong, but not perfect, and in this case, fails.

Merkle-Damgard - 

1. assume they mark a query on MAC oracle, so they know H(k1 | m) (don't know parameters, only result)
Merkle Damgard splits the input into blocks, final one being an "extension" block. However, we can use that extension block to hash a new message, so by running our oracle, grabbing the extension block and then hashing a new message on that gives the hash without knowing the key.

## Append the Key
Processing m || k means that the output block doesn't include the key?


## HMAC Construction
1. First hash key and message
2. XOR something dont think its particularly important
3. Then we hash key and result of above
4. Effectively the same as the key on both sides