![[hash_constructions_i_lecture_11.pdf]]

# Domain Extension Problem
Hash functions must handle arbitrary-length inputs and produce a fixed-size output, regardless of input size. 
It is much easier to build fixed-length hash functions
So, we want to **transform fixed-length into variable-length**
1. Take a compression function $G$ (which is secure for fixed inputs)
	- Compressing by 1 bit is as hard as compressing by many bits
2. Use it to build a hash function $H$ (which will be secure for arbitrary inputs)

## Why Fixed-Length is Easier

1. Simpler security analysis
	- Fixed I/O sizes
	- Clear compression ration
	- Easier to prove security bounds
2. Better building blocks
	- Can use block-ciphers directly
	- Well-studied cryptographic primitives
	- Easier to optimise for specific sizes
3. Cleaner mathematically
	- No padding complications
	- Direct security reductions
	- Clearer performance characteristics

But in the real world, we need variable-length capability.
# Merkle-Damgård Transform
**Input:** Compression function $G$, takes bit string of size $n+n'$ and outputs bit string of size $n$, where $n + n' \geq 2n$.
**Output:** Hash function $H$ takes a bit string of any size and outputs a bit string of size $n$.

**Parameters:**
- $l \geq n'$: Length encoding parameter
	- Bits reserved for final block or padding 
- $IV \geq {0,1}^n$: Initialisation Vector

**Approach**:
1. Pad input to a multiple of $n'$ bits
2. Split that into blocks of $n'$ bits
3. Process blocks sequentially using $G$
4. Chain the outputs. Compress block, use prev compressed result + this block and compress again. repeat until we've done this for every block
5. Return final output
**Sequential chaining maintains security**
## Algorithm
Input: Message $x$ of length $L \geq 2^l$
1. Pad $x$ using a secure padding scheme to a multiple of $n'$ bits
2. Parse padded string as blocks $x_{1}, x_{2},\dots,x_{b}$, each $n'$ bits wide
3. Initialise the initialisation vector: $z_{0} \leftarrow IV$
4. For $i=1$ to $b: z_{i}\leftarrow G(z_{i-1} || x_{i})$
	- For each block, compress the concatenation of the result of the previous block compression and this raw of this one.
5. Return result, $z_{b}$
**Terminology:**
- Message blocks: $x_{1}, x_{2},\dots,x_{b}$, input blocks after padding
- Chaining variables: $z_{0}, \dots,z_{b}$, intermediate hash values
- Padding block: Additional bits added to reach multiple of $n'$

**Any collision in $H$ implies a collision in $G$** -> If an attacker manages to break $H$ by finding a collision, then we can immediately break $G$. Therefore, if we can prove $G$ is secure (which we established is simpler to do), then we imply that $H$ is collision-resistant.
## Diagram

![[Pasted image 20261204145751.png]]

Each compression:
1. Takes the $n$ bit chaining variable + $n'$ bit message block
2. Produces an $n$ bit value
3. Final output is the has value
## Padding Schemes and Security
### Padding block structure
$$PB = 1 \space ||\space 0^k\space||\space ⟨L⟩_{l}$$
- First bit is always 1
- $k$ zero bits to reach correct length 
- Last $l$ bits encode message length $L$ in binary
### Padding Algorithm
1. Append bit $1$ to message $x$
2. Append k$ zero bits so total length $= n' - l (n' \text{ mod } n' )$
3. Append $l$-bit encoding of original message length $L$
4. Result has length that's a multiple of $n'$

Example ($n' = 8, l = 3$):
* Message: `10` (length 2)
* Add `1`: `101`
* Add zeros: `10100` (5 bits, need $8-3=5$ total before length)
* Add length: `10100010` (length $2 = \texttt{010}$ in 3 bits)

Important: Even if message length is multiple of $n'$, still add full $n'$-bit padding block
### Zero-Padding Attack
Lets take a naive approach where we pad with only zeroes. $n=n'=4$.

- Message 1: x=`10`
- Zero-pad that to $n$ (4) bits: `1000`
- Hash: $H(10) = G(IV || 1000)$
- Message 2: x' = 100
- Zero-pad: `1000`
- Hash: $H(100) = G(IV || 1000)$

Notice that $H(10) = H(100)$, we've collided without breaking the compression function!

So why does our padding work?
1. Length encoding prevents different-length messages colliding
2. Initial `1` bit uniformity ensures unambiguous parsing
3. Security proof relies on proper padding

### Merkle-Damgard Security
Recall our and adapt our earlier theorem, if 𝐺 is collision-resistant, then Merkle-Damgård construction 𝐻 is collision-resistant.

**Proof**: Show any collision in $H$ gives a collision in $G$.
Let $x \neq x'$ with $H(x) = H(x')$ and lengths, $L,L'$, i.e., assume that H has a collision.
#### Case 1: $L \neq L'$
*Different message lengths*
1. Final blocks differ in length encoding.
2. Last compression calls have different inputs but produce the same output.
3. Thus, collision in G, proof by contradiction.

$H$ is built out of $G$, so if $H$ collides in this case, the very last step of Merkle–Damgård must produce the same final output for $x$ and $x'$, i.e., $G(z_{k-1} \,\Vert{}\, x_{k}) = G(z'_{k'-1} \,\Vert{}\, x'_{k'})$. Our assumption includes that $L \neq L'$, and since the final blocks $x_k$ and $x'_{k'}$ encode the respective message lengths, they must be distinct ($x_k \neq x'_{k'}$). Thus, $G$ produces the same output on two different inputs—a collision. Since $G$ is collision-resistant, we have reached a contradiction; therefore, $H$ cannot collide when $L \neq L'$.
#### Case 2: $L = L'$
*Same message lengths*
1. Find first position where chaining variables differ
2. Collision occurs in next compression call

Similar to case 1, however instead of knowing for sure that the final compression call is different (due to different length encodings), we just know one pair of $G$ calls have different inputs but the same output, so we look for the first one where this is the case (presumably its possible for the process to be the exact same up to a certain point, but if $x \neq x'$ then at some point they must branch). 
## Davies-Meyer Compression Function
**Goal:** Construction a compression function that takes an input string of length $n + n'$ and outputs a string of length $n$.

Built out of a block cipher $F$ with:
- $n'$ bit key
- $n$ bit block length
- Strong security

**Construction:** $G(x,m) = F_{x}(m) \oplus m$
- $x:$ key, often message block
- $m$: data input, often chaining variable
- $F_{x(m)}$: Encrypt $m$ under key $x$
- Final XOR with plaintext $m$

In Merkle-Damgård context: $𝑧_{i} = 𝐺(𝑥_{i}, 𝑧_{i-1}) = 𝐹_{x_{i}} (𝑧_{i-1}) \oplus 𝑧_{i-1}$

XOR ensures that the compression function isn't invertible
### Davies-Meyer Security
***If $F$ is an ideal cipher, then Davies-Meyer satisfies security.***

Ideal cipher assumptions:
1. $F$ behaves independently on different keys, even if the difference is only one bit
2. $F$ behaves pseudorandomly 

Practical challenges:
- Real block ciphers may not satisfy ideal cipher assumptions
	- For example, if keys are related, then related-key attacks are possible 
- Thus, we can't just rely on security proof for ideal ciphers, we need to look at individual constructions of davies-meyer

# Real-World Hash Functions
## MD5
Designed using Merkle-Damgard
1. 512 bit input blocks -> 128 bit output
2. 4 rounds, 16 steps per round
3. Davis-Meyer style compression functions

Originally believed to be collision-resistant, but has been completely broken:
- Collisions can be found in under 1 minute on a standard PC
- Attacks exploit compression function weaknesses
- However still has preimage resistance, which means that attacks aren't really practical
### Flame malware (2012)
- Forged Microsoft code signing certificates by exploiting MD5 collisions
- Meant that malware was able to mask as legitimate Microsoft update
- Learned that MD5 must not be used where collision resistance is necessary.
## SHA-1
Specifications:
- 512-bit input blocks → 160-bit output
- Merkle-Damgård transform
- Compression function inspired by MD5 but improved

Security evolution:
- Originally considered secure, but attacks developed showing vulnerabilities
- In a similar state to MD5, collision resistance is broken but preimage resistance is still intact
- Deprecated for collision-resistance applications, but allowed for HMAC and other non-collision uses
## SHA-2
Current standard, with variants:
- SHA-256: 256-bit output, 256-bit internal state, 64 rounds
- SHA-384: 384-bit output, 512-bit internal state, 80 rounds 
- SHA-512: 512-bit output, 512-bit internal state, 80 rounds

Design
- All use Merkle-Damgård transform
- Improved compression functions vs SHA-1
- Different internal word sizes (32-bit vs 64-bit) 
- More rounds for increased security margin

Current status:
- No practical attacks on any SHA-2 variant
- SHA-256 widely deployed in many applications 
- Expected to remain secure for foreseeable future 

SHA-3 note:
- SHA-3 exists (2015) but coexists with SHA-2 
- Different internal structure (sponge construction) 
- SHA-2 still preferred in most application
## Evolution and Lessons

![[Pasted image 20261210125220.png]]

**Lessons**: 
1. Include security margins, for example, if an attack can't be done above 10 rounds, implement 64 rounds, not 12, or use a 256 bit key even if 128 is considered secure.
2. Constantly attack so vulnerabilities can be found before threat actors do.