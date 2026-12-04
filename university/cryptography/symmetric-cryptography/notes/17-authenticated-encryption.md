![[authenticated_encryption_lecture_14.pdf]]

Sometimes we want some things to be public, like identity on the blockchain, for example

Previously
- Encrpytion provides confidentiallity
- MACs integrity
- Often need both

## Encryption Forgeability Game

- Essentially the same as the MAC game, but adversary produces a ciphertext and a tag instead of plaintext and a tag.
- If the adversary's message decrypts successfully with a valid tag from a plaintext that they didn't query, then they win.

A scheme is Authenticated Encryption secure if it wins the game above and 

# Generic Constructions
Assuming we have secure MACs and secure encryption schemes, how do we combine them securely (because it is possible to do so insecurely)

Three approaches:
1. Encrypt-and-authenticate
	- Do both separately in parallel
2. Authenticate-then-encrypt
	- Compute the tag, then encrypt the message and tag together
3. Encrypt-then-authenticate
	- Encrypt the message, compute tag over ciphertext
## Encrypt and Authenticate
- Sender computes the ciphertext and tag, sends both.
- Receiver decrypts the ciphertext, if the message is valid, then verify the tag.

Issues:
1. MAC may leak information:
	- 
2. Deterministic MAC breaks CPA security:
	- 

So, problematic.

## Authenticate-then-Encrypt
Sender computes the tag, then encrypts alongside the plaintext and sends the result. Receiver computes the plaintext, then verifies from the tag.

Vulnerable to padding oracle vulnerabilities, though technical depth is out of scope.

1. We are sending a ciphertext. If we try and decrypt it, it'll only be valid if the padding blocks used in (something) is valid?
2. POODLE lets us try a bunch of decryptions to something and something padding block.

asd
1. Adversary gets valid ciphertext, broken up into blocks. Last block is padding.
2. Take ciphertext, replace last block with $C_{1}$, attempt to decrypt second-to-last block?
3. That gives us some expression $v$ = (look at slide)
4. Ciphertext correctly decrypts if the last byte of our result is equal to 15, so we can try decryptions with different $IV$s until we find a valid $v$.
5. This gives us one byte of $m_0$

This attack killed SSL 3.0!

## Encrypt-then-Authenticate
Encrypt ciphertext, compute tag on ciphertext. Send both (tag is plaintext). Tag will reveal info about ciphertext, but that's fine.

1. Tag verification happens before decryption

# Secure Communication Sessions
Two parties want to communicated secretly and authenticatedely.

1. Alice and Bob keep a counter of the number of messages A -> B and B -> A. This info is used for the tag.(?)
	- Prevents replay and re-ordering attacks.
2. Sender takes corresponding counter
3. Encrypts and tags, includin the counter
4. Send and increment.

